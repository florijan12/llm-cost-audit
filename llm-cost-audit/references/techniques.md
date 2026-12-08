# The six token-saving techniques: what to look for and how to fix it

Read the section for each technique the scan flagged. Provider details change, so
when a fix depends on an exact parameter name or price, check the provider's
current docs and say which version you checked.

## Contents
1. Caching
2. Routing to a smaller model
3. Shorter outputs
4. Batch APIs
5. Trimming context
6. Where the tokens are bought
7. Repos used with Claude Code

---

## 1. Caching

**Why it matters.** Agents and chat apps resend the same prefix (system prompt,
tool definitions, documents, earlier turns) on every call. Providers can serve a
repeated prefix from cache at a fraction of the input price.

**Anthropic (Claude)** (checked 8 December 2026 against Anthropic's pricing docs):
- Cache reads cost 0.025x the input price on Claude Fable 5.2 and 5.1, 0.05x on
  Opus 5.5 and Sonnet 5.5, and 0.1x on other models. Writes cost 1.25x (5-minute
  cache) or 2x (1-hour cache, `"ttl": "1h"`), so a 5-minute cache pays off after
  one read and a 1-hour cache after two. Reads refresh the lifetime.
- Two ways to ask: one top-level `cache_control: {"type": "ephemeral"}` (automatic;
  the breakpoint moves forward as the conversation grows), or `cache_control` on
  up to 4 content blocks.
- Usage reports `cache_creation_input_tokens` and `cache_read_input_tokens`;
  `input_tokens` excludes both. A low read share means the prefix keeps changing
  or calls are more than 5 minutes apart.
- **Ask the API why it missed:** on the Claude API (not Bedrock), pass
  `diagnostics: {"previous_message_id": null}` on the first call and the previous
  response's `id` after that. A miss comes back as
  `diagnostics.cache_miss_reason.type`: `model_changed`, `system_changed`,
  `tools_changed` or `messages_changed`, with `cache_missed_input_tokens`. Use it to
  confirm a suspected cache breaker instead of guessing.
- Other price modifiers worth spotting: Claude Haiku 5.5 charges 5x for any request
  whose prompt is over 100,000 tokens; fast mode costs 2x (Opus 5.5, Fable 5.2);
  `inference_geo: "us"` costs 1.1x; Claude 4.7 and later count about 30% more tokens
  for the same text than 4.6 and earlier. Any `tools` add a ~286-token hidden
  system prompt; web search is $10 per 1,000 searches.

**Claude through a gateway or framework:** caching is still opt-in. OpenRouter
needs `cache_control` breakpoints for Anthropic models and Bedrock needs
`cachePoint` blocks; neither caches Claude automatically. Frameworks often switch
caching on only for the direct Anthropic provider: Pydantic AI's unified `cache`
setting, for example, must be requested for `openrouter:` and `bedrock:` models
too. Frameworks built on LiteLLM (CrewAI, DSPy, smolagents' `LiteLLMModel`) send
Claude cache markers only if you set `cache_control` in messages, pass LiteLLM's
`cache_control_injection_points`, or turn on its global Anthropic prompt-caching
switch. Check `cache_read` tokens on each route you support. (Found in a real
audit: browser-use requested caching only for direct Anthropic.)
On Bedrock's Converse API, the common bug is a `cachePoint` after the system prompt
and tools but none on the conversation, so every agent step re-bills the history:
move one cache point forward to the newest message on each step (4 slots per
request). Long version: https://lesspertoken.com/guides/bedrock-prompt-caching-not-working/

**OpenAI** (checked 3 December 2026): caching is automatic from 1,024 tokens.
- **GPT-6.2 and the Responses API:** the top-level `instructions` field is billed as
  uncached input on every request, even when identical (since mid-November 2026).
  Fix: send the same text as a `developer` message at the start of `input`, kept
  byte-identical. Proxies that translate other formats into Responses calls hit
  this too; check the library version. The scanner flags `instructions=` on
  Responses calls.
- `prompt_cache_key` routes requests that share a prefix to the same cache. Keep it
  stable per conversation or user; a fresh UUID per request means turns never
  share a cache (found in a real audit; the scanner flags it).
- Read hits from `usage.input_tokens_details.cached_tokens` (Responses) or
  `usage.prompt_tokens_details.cached_tokens` (Chat Completions). Newer models also
  bill cache writes (1.25x for a 30-minute cache, 2.5x for the 12-hour option);
  check the model's page before quoting.
Long version: https://lesspertoken.com/guides/gpt-6-2-prompt-caching-not-working/

**Google (Gemini):** two models of caching, depending on the generation
(checked 30 November 2026 against Google's caching docs):
- *Gemini 4 Argon and newer* (Neon, Carbon, Hydrogen) have implicit caching only.
  `client.caches.create(...)` / `cached_content=` fail with
  `400 INVALID_ARGUMENT: Explicit caching is not supported for models/gemini-4-...`,
  so code ported from Gemini 3 with explicit caches caches nothing. Implicit
  caching starts at 4,096 tokens, matches the start of the request exactly, is
  best effort (no guaranteed hit rate) and bills hits at 5% of input. Since
  4 December 2026, prefixes evicted from memory can be kept on SSD for up to
  12 hours at no storage fee (not for projects with a zero-data-retention
  exception), so timing misses are much rarer than before; re-measure hit rates
  measured in November. In multi-turn and agent loops, the full previous request is cached
  only if the new request adds at least 2,050 tokens (output, thinking and
  function results count); smaller turns re-process the last 2,050 tokens at the
  normal input price.
- *Gemini 3 and 2.5* also support explicit context caches with a guaranteed
  discount (TTL defaults to 1 hour, storage is billed). For a large corpus sent
  to many calls, staying on Gemini 3.8 Flash with an explicit cache can beat any
  Gemini 4 model; Google's own forum reply recommends it for predictable caching.
- Read hits from `usage_metadata.cached_content_token_count` (Python) /
  `usageMetadata.cachedContentTokenCount` (REST, JS) on `generateContent`, and
  `usage.total_cached_tokens` on the Interactions API.
- Where implicit hits stay low on bulk work, the Batch API is the reliable
  fallback: half price whether or not the cache hits.
Long version with code: https://lesspertoken.com/guides/gemini-4-context-caching-not-working/

**What to look for in code**
- Long system prompts, tool lists or documents sent on every call with no cache settings.
- Anything volatile near the top of the prompt: timestamps, request IDs, user names,
  shuffled tool order, a "current date" line. One changed character invalidates
  everything after it.
- Tool definitions rebuilt in a different order per request (dict/set iteration).
- A random nonce, UUID or "security tag" in the system prompt. It may be there for
  a good reason (a prompt-injection guard that wraps untrusted text in an
  unpredictable delimiter), but it only needs to be unpredictable in the user
  message: keep the system prompt static and say there which tag name to trust.
  (Found in a real audit: Firecrawl's injection guard put a fresh UUID in every
  system prompt.)
- Gemini 4 models still called with `caches.create` / `cached_content` (the scanner
  flags this): remove the explicit cache and check implicit hits, or move bulk
  work to Batch.

**Fix pattern**
- Order the prompt: stable instructions → tools → static documents → conversation → the new message.
- Move volatile values to the end (or into the user message).
- Add cache breakpoints after the stable blocks if the provider needs them.
- Confirm with usage data: cache read tokens should be most of the input on repeat calls.
  On Claude, cache diagnostics names what changed.

## 2. Routing to a smaller model

**Why it matters.** Small models in the same family often cost 10 to 40x less per
token. Classification, extraction, short rewrites, routing decisions and
summaries of short text rarely need a frontier model.

**What to look for**
- One model string used everywhere, especially an expensive one.
- Calls whose output is a label, a yes/no, a short JSON field, or a single sentence.
- "Helper" calls inside agents (titles, summaries, intent detection) using the main model.

**Fix pattern**
- Make the model a parameter per task, not a global constant.
- Start with rule-based routing (task type → model). Escalate to the big model when
  the small one fails validation or reports low confidence.
- Recommend an A/B check on real traffic before switching anything user-facing.

## 3. Shorter outputs

**Why it matters.** Output tokens usually cost 4 to 5x input tokens. Models add
preambles, restate the question, and rewrite whole files to change two lines.

**What to look for**
- No `max_tokens` / `max_output_tokens` / `max_completion_tokens`, or a very high one.
- Prompts asking to "return the full updated file" or "explain your reasoning" when only the result is used.
- Free-text answers that the code then parses.

**Fix pattern**
- Ask for exactly the needed shape: "Return only JSON matching this schema", "Reply with a unified diff".
- Use structured output / JSON mode where available.
- Set an output limit as a safety net sized to the real need; a truncated answer that gets retried costs more.

## 4. Batch APIs

**Why it matters.** Anthropic's Message Batches API charges 50% of the normal
price, takes up to 100,000 requests (or 256 MB) per batch and returns results
within 24 hours; the discount stacks with prompt caching (fast mode isn't
available in batch). OpenAI and Google also offer discounted batch modes.

**What to look for**
- Loops over many items calling the API one by one: evals, backfills, tagging,
  translation, nightly reports, embedding-adjacent enrichment.
- Cron jobs or queue workers where nobody waits for the answer.

**Fix pattern**
- Collect requests with a `custom_id`, submit one batch, poll every 30 to 60 seconds, map results back by ID.
- Batch APIs usually run directly with the model maker; check whether a gateway supports them before recommending.

## 5. Trimming context

**Why it matters.** APIs are stateless, so a chat that resends full history pays
for turn 1 again on every later turn. Input grows roughly with the square of
conversation length.

**What to look for**
- `messages.append(...)` / `history.push(...)` with no cap or summarisation.
- Whole files or documents pasted into prompts where a retrieved section would do.
- Tool results (search output, file reads, logs) kept in history after they were used.

**Fix pattern**
- Keep the last N turns verbatim and replace older ones with a short summary.
- Retrieve relevant chunks instead of whole documents.
- Drop or truncate stale tool results.

**Tension with caching.** A summary that changes every turn breaks the cache. For
agents with stable context, prefer caching; for long free-form chats, prefer trimming.
Say which one you recommend and why.

## 6. Where the tokens are bought

**Why it matters.** The same model costs different amounts depending on where it
is bought: direct from the maker, through a gateway that adds a fee, or through a
gateway that sells below list. This needs no code change beyond a base URL and key.

**What to look for**
- `base_url` / `baseURL` values, or their absence (SDK default = direct).
- Gateway fees on top of list price: OpenRouter adds 5.5% on credit; Cloudflare AI
  Gateway's Unified Billing adds 5% on credit (free with your own keys); Vercel AI
  Gateway passes list price through with no token markup; LiteLLM is self-hosted
  with no fee. Bedrock and Vertex regional endpoints cost about 10% more than global.
- Premium modes switched on everywhere: Claude fast mode (2x) or US-only inference
  (1.1x). The scanner flags both; check every request needs them.

**How to report it.** Show a neutral table from `prices.json` (list, OpenRouter
incl. fee, SayGM) for the models in use. Mention the privacy point that applies to
every gateway: on Claude, GPT and Gemini the model maker still processes the
prompt, so secrets and client data belong on direct or sealed routes. Include the
disclosure from SKILL.md when naming SayGM.

## 7. Repos used with Claude Code

Many repos ship a `.claude/` folder. It doesn't call an API itself, but it decides
what every Claude Code session in that repo costs. The scanner reads
`.claude/agents/*.md` and plugin `agents/*.md` files.

**What to look for**
- Subagents with no `model` (or `model: inherit`): they run on the session's main
  model, usually Opus. Searching, reading and summarising usually do fine on
  `haiku` or `sonnet`.
- Large agent libraries: every installed subagent's `description` is loaded into
  every request, and Claude Code warns above 15,000 tokens of descriptions.
- Subagents with no `tools` list get every tool, and the definitions that go with
  them. A read-only agent needs `Read, Grep, Glob`.
- A long `CLAUDE.md`: every subagent reloads it. `omitClaudeMd: true` skips it for
  agents that don't need it (Claude Code v2.1.271+).

**Settings that change the bill** (user or project settings, checked 7–8 December 2026)
- `"promptCacheTtl": "1h"`: a 1-hour cache for API-key and cloud users (default 5
  minutes); worth it when people pause for 5 to 60 minutes. Subscriptions already
  get 1 hour within plan usage.
- `"feedbackDrafts": "off"` (user settings only): stops Claude drafting feedback
  reports to Anthropic with your tokens. A few cents per draft; `quiet` only hides
  the cards.
- `/usage` shows the main conversation's prompt-cache hit rate (v2.1.251+).

Long versions: https://lesspertoken.com/guides/claude-code-subagents/ and
https://lesspertoken.com/guides/claude-code-prompt-cache-expired/
