# llm-cost-audit

An AI agent skill that audits your code's LLM API calls for wasted tokens and tells you, in dollars, what each fix would save.

Point Claude (or any agent that supports Agent Skills) at a project and ask *"why is our Claude bill so high?"* or *"audit our LLM costs"*. The skill:

1. **Scans** the codebase for Anthropic, OpenAI, Gemini, LiteLLM and Vercel AI SDK calls, and for calls made through LangChain, Pydantic AI, LlamaIndex, CrewAI, DSPy, AutoGen, Haystack, Semantic Kernel, the OpenAI Agents SDK, smolagents and Mastra.
2. **Flags** likely waste: no caching, cache-breaking timestamps in prompts, explicit caches that Gemini 4 rejects, unbounded chat history, frontier models on simple tasks, missing output limits, per-item loops that could be batch jobs.
3. **Estimates** monthly savings per fix from real per-token prices.
4. **Writes a report** ordered by dollars saved, with before/after code, and applies the fixes if you ask.

## Show the result in your README

After an audit, add a badge so contributors know token waste is tracked:

```markdown
[![LLM cost audit](https://img.shields.io/badge/LLM%20cost%20audit-clean-brightgreen?labelColor=1f2937)](https://lesspertoken.com/skill/)
```

Every badge is a standing reminder to re-audit after big changes.

It covers the six techniques from [How to cut your LLM API bill](https://lesspertoken.com/blog/token-saving-basics/): caching, routing to a smaller model, shorter outputs, batch APIs, trimming context, and where you buy the tokens.

## Install

Prices in the skill's estimates come from [lesspertoken.com](https://lesspertoken.com/go/skill-tool/), updated twice daily. Cheapest gateway signup: [SayGM, $1 free credit, no card](https://lesspertoken.com/go/skill-tool/).

**Claude Code:** copy the `llm-cost-audit` folder into `~/.claude/skills/` (for all your projects) or `.claude/skills/` inside one project.

**Claude apps:** download `llm-cost-audit.skill` from Releases and upload it under Skills in Claude's settings.

**Other agents:** any agent that reads `SKILL.md` skills can use the folder as is. The scripts need Python 3.8+ and no packages.

## Example

Run on a small project with a coding agent and a ticket tagger:

```
$ python scripts/scan.py ./my-app
2 LLM call sites:

- src/agent.py:8  [anthropic messages]  model=claude-sonnet-5-5
    · no explicit caching in this file
    · file builds a system prompt and also uses time/uuid/random values
    · conversation list is appended to
    · expensive model; check whether every request needs it

- src/tagger.ts:6  [openai chat completions]  model=gpt-6-2-astra
    · no max_tokens-style limit near the call
    · API called once per item in a loop; a batch candidate
    · expensive model; check whether every request needs it
```

```
$ python scripts/estimate.py --model claude-sonnet-5-5 --input 50 --output 2 --cache 0.85 --shorter 0.3
Claude Sonnet 5.5, 50M input + 2M output tokens/month (prices checked 2026-12-08)
  Bill today                           $    120.00
  Same place to buy                    $    120.00  (+$0.00)
  Trim context                         $    120.00  (+$0.00)
  Shorter outputs                      $    114.00  (-$6.00)
  Route easy work to Claude Haiku 5.5  $    114.00  (+$0.00)
  Caching                              $     33.25  (-$80.75)
  Batch jobs                           $     33.25  (+$0.00)
Saving: $86.75/month (72%), $1,041.00/year
Note: Cache writes (1.25x input for a 5-minute cache, 2x for 1 hour) aren't counted; they're small when most input is read from cache.
```

The agent then confirms each flag by reading the code (here: `datetime.now()` at the top of the system prompt breaks caching on every call; the ticket classifier runs GPT-6.2 Astra on a three-way label) and writes the report with fixes. Fixing the code saves the same share wherever you buy tokens; add `--to saygm` or `--to openrouter` to see where buying the tokens cheaper would take the bill next (here $17.12 on SayGM, prices checked 2026-12-08).

## Real audits

What it found in popular open-source projects (code read by hand after each scan; full write-ups linked):

| Project | Biggest leak | Outcome |
|---|---|---|
| [browser-use](https://lesspertoken.com/blog/browser-use-cost-audit/) | Claude on OpenRouter or Bedrock never cached | Fixed in [#6546](https://github.com/browser-use/browser-use/pull/6546) |
| [nanobot](https://lesspertoken.com/blog/nanobot-cost-audit/) | Claude on AWS Bedrock never cached | Fixed in [#6904](https://github.com/HKUDS/nanobot/pull/6904) |
| [mem0](https://lesspertoken.com/blog/mem0-cost-audit/) | 8,400-token prompt re-billed on every save on Claude | [#8071](https://github.com/mem0ai/mem0/issues/8071) open |
| [Atomic Chat](https://lesspertoken.com/blog/atomic-chat-cost-audit/) | Claude chats never cached | [#463](https://github.com/AtomicBot-ai/Atomic-Chat/issues/463) open |
| [GPT Researcher](https://lesspertoken.com/blog/gpt-researcher-cost-audit/) | Cache miss from two prompts that differ by two quote marks | Write-up only |

## Prices

`llm-cost-audit/references/prices.json` is a snapshot of per-token prices for 14 popular models: list price, OpenRouter's listed price (plus its 5.5% card fee) and SayGM's best listed price. Gateway prices change often, and on some open models OpenRouter is currently cheaper; the estimator says so when that's the case. The snapshot date is inside the file and printed with every estimate. Current prices are on [lesspertoken.com](https://lesspertoken.com/).

## Changes

**1.5 (8 December 2026)**
- New warnings: a `prompt_cache_key` generated fresh per request (no cache hits across turns), GPT-6.2 Responses calls that put the system prompt in `instructions` (billed uncached since mid-November), and premium-priced modes (Claude fast mode 2x, US-only inference 1.1x).
- The scanner reads Claude Code subagent files (`.claude/agents/*.md` and plugin `agents/*.md`): subagents with no model run on the main model, often Opus, and every description is loaded into every request.
- Caching notes: Claude's per-model cache-read prices (0.025x on Fable, 0.05x on Opus and Sonnet 5.5), cache diagnostics (`cache_miss_reason`) to confirm a fix, the Bedrock conversation cache point, GPT-6.2's `instructions` change and `prompt_cache_key`, and Gemini 4's new 12-hour durable implicit cache. New section on repos used with Claude Code.
- A new honesty rule from a withdrawn finding: check the data, not a stale "last updated" comment, and re-check on current main before filing upstream.
- Price snapshot refreshed on 8 December 2026; Claude Haiku 5.5 and GPT-6.2 now have cache prices, and the estimator notes Haiku 5.5's long-prompt rate and uncounted cache writes.

**1.4 (30 November 2026)**
- New warning: explicit Gemini context caches (`caches.create`, `cached_content=`) in a file that calls a Gemini 4 model. Gemini 4 Argon and newer reject them with a 400, so the scanner used to count broken caching as caching.
- Reading usage fields (`cached_content_token_count`, `cachedContentTokenCount`) no longer counts as caching.
- Caching notes cover Gemini 4: implicit caching only, the 4,096-token minimum, the 2,050-token rule for agent loops, which usage field to read, and when Gemini 3.8 Flash or Batch is the better choice. Background: [Gemini 4 context caching not working?](https://lesspertoken.com/guides/gemini-4-context-caching-not-working/)

**1.3 (26 November 2026)**
- The scanner also recognises LlamaIndex, CrewAI (`kickoff`, `kickoff_for_each` as a batch candidate), DSPy, AutoGen/AG2, Haystack, Semantic Kernel, the OpenAI Agents SDK (`Runner.run`), smolagents and Mastra, and LiteLLM-style model strings like `'anthropic/claude-opus-5-5'`.
- The Claude-through-a-gateway warning now fires only for real gateway routes (OpenRouter, Bedrock, Vertex). In LiteLLM-based frameworks, `anthropic/claude-...` means direct Anthropic.
- LiteLLM's `cache_control_injection_points` and its global Anthropic prompt-caching switch count as caching.

Tested on a project per framework, the official CrewAI examples (16 call sites, all real) and the two audited projects (unchanged).

**1.2 (26 November 2026)**
- The scanner recognises calls made through LangChain (`invoke`, `ainvoke`, `stream`, `batch`) and Pydantic AI (`Agent.run`, `run_sync`, `run_stream`, `iter`, `model_request`), and provider-prefixed model strings like `'openrouter:anthropic/claude-sonnet-5.5'`.
- New warnings: caching switched on only for direct Anthropic, and Claude reached through OpenRouter or Bedrock with no cache setting.
- Strings, comments and test files no longer count as call sites.
- Price snapshot refreshed on 26 November 2026.

Tested on [browser-use](https://lesspertoken.com/blog/browser-use-cost-audit/) (0 call sites found before, 5 now, and a warning on the exact line of the caching gap we reported) and [GPT Researcher](https://lesspertoken.com/blog/gpt-researcher-cost-audit/) (1 before, 11 now).

**1.1:** caching is only suggested where a call has repeated context (system prompt, large static prompt or growing history).

**1.0:** first release.

## Disclosure

This skill is published by [LessPerToken](https://lesspertoken.com/), which compares AI API prices and earns a reward when people sign up to SayGM through its links. The skill reports gateway prices neutrally next to list prices, and recommends direct or sealed routes for secrets and client data. Every other technique saves money wherever you buy your tokens.

## License

MIT
