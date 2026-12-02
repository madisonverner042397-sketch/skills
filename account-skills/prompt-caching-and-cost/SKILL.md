---
name: "prompt-caching-and-cost"
description: "Cut Claude API cost and latency with prompt caching, cache diagnostics, and the Message Batches API (50% off). Use when placing cache_control breakpoints, debugging cache_read_input_tokens of 0, pre-warming a cache, choosing 5-minute vs 1-hour TTL, combining caching with tools, or sending large async/eval workloads through Message Batches."
---

# Prompt Caching & Cost Optimization

Cut Claude API cost and latency with prompt caching, cache diagnostics, and the Message Batches API. Use this skill when designing or debugging cached prefixes, investigating `cache_read_input_tokens` of 0, pre-warming a cache, combining cache with tools, or sending large async workloads at 50% off.

## Prompt caching in one minute

Prefix match is **byte-for-byte**. The cache covers `tools` → `system` → `messages` (in that order) up to a `cache_control` breakpoint. Any change at one level invalidates that level and everything after it.

Two ways to opt in (no beta header on the Messages API):

```python
# Automatic: breakpoint is applied to the last cacheable block and moves forward each turn.
client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    cache_control={"type": "ephemeral"},  # optional ttl: "1h"
    system="Stable instructions...",
    messages=[...],
)

# Explicit: place cache_control on the last *stable* block (tools, system, or a content block).
system=[{"type": "text", "text": "...", "cache_control": {"type": "ephemeral"}}]
```

Default TTL is **5 minutes**, measured from the *start* of the request that wrote or read the entry (generation time counts against the TTL). A hit refreshes the TTL at no extra charge. Max **4** breakpoints per request. Automatic caching uses one of those slots.

### Pricing multipliers (stack with Batch and long-context pricing)

- 5-minute cache **write**: 1.25× base input
- 1-hour cache **write**: 2× base input
- Cache **read**: typically 0.1× base input (0.025× or 0.05× on some newest models — check current pricing)

Verify with usage: `cache_read_input_tokens` + `cache_creation_input_tokens` + `input_tokens` (tokens *after* the last breakpoint). If both cache fields are 0, the prefix was not cached.

### Minimum cacheable prefix (Claude API and similar platforms)

Shorter prefixes are processed **without caching and without an error**. Approximate minima:

- ~512 tokens: newest Fable / Mythos / Opus 5.5 / Opus 5 / Sonnet 5.5 / Haiku 5.5
- ~1,024 tokens: Opus 4.8, Sonnet 5 / 4.6 / 4.5
- ~2,048–4,096 tokens: some older Opus / Haiku 4.5

A cache entry becomes readable only after the first response *starts*. For parallel traffic, wait for that first response before sending the rest.

## Placement patterns

1. Put **stable** content first: frozen tool list, deterministic schemas, system prompt, large documents, few-shot examples.
2. Put **volatile** content after the last breakpoint: timestamps, request IDs, the new user turn.
3. Start with automatic caching for multi-turn chats. Use explicit breakpoints when sections change at different frequencies (e.g. cache tools+system at one breakpoint, growing history at another).
4. Longer TTLs must appear **before** shorter ones (1h before 5m).
5. Mid-conversation operator instructions: on supported models (not Sonnet 5), append `{"role": "system", ...}` inside `messages` instead of editing top-level `system`, so the cached prefix stays intact.

### What can / cannot be cached

**Can:** tool definitions, system blocks, text / images / documents, `tool_use` and `tool_result` blocks.

**Cannot cache directly:** thinking blocks (they can still be cached *alongside* other previous-turn content), citation sub-blocks (cache the top-level document instead), empty text blocks.

### What silently invalidates the cache

| Change | Effect |
| --- | --- |
| Tool definitions (name, description, schema, order) | Entire cache |
| Web search / citations toggle, `speed: "fast"` | System + messages |
| `tool_choice`, adding/removing images | Messages |
| Thinking config / `output_config.effort` | Messages always; tools+system on some models. Explicitly setting the *default* effort is a no-op. |
| Non-deterministic JSON key order (Go, Swift, etc.) | Misses that look random |

Server-tool results (web search/fetch, code execution) get an **automatic 5-minute** breakpoint during the agentic loop — but only if the request already has at least one `cache_control`. Those writes show up as `cache_creation.ephemeral_5m_input_tokens` even when your markers use `ttl: "1h"`. `defer_loading` (tool search) preserves the prefix when discovered tools load as `tool_reference` blocks.

## 1-hour TTL, pre-warming, and batches

**Use 5m** if the same prefix is reused more often than every 5 minutes (hits refresh for free). **Use 1h** when follow-ups are often >5 minutes apart, when TTFT after a gap matters, or to improve rate-limit utilization (cache hits do not count against the rate limit).

**Pre-warm** with `max_tokens: 0` and an *explicit* breakpoint on the shared prefix (not automatic caching — automatic would key the entry to the placeholder user message). The placeholder can be any non-whitespace string such as `"warmup"`. Response: empty `content`, `stop_reason: "max_tokens"`, usage populated (write billed, zero output tokens). Re-warm before TTL expiry. Not supported inside Message Batches.

**Message Batches (50% off all usage):** `client.messages.batches.create(requests=[{custom_id, params}, ...])` → poll until `processing_status == "ended"` → `results(id)`. Key results by `custom_id` (order is not guaranteed). Limits: 100,000 requests or 256 MB, whichever first; most finish within 1 hour, expire at 24 hours; results downloadable for 29 days from `created_at`. `custom_id` is `^[a-zA-Z0-9_-]{1,64}$`.

Not supported in a batch: `stream`, `speed` (fast mode), server-side `fallbacks`, `max_tokens: 0`. Cache discounts **stack** with the 50% batch discount, but hits are best-effort (~30–98%). Prefer `ttl: "1h"` and identical `cache_control` blocks across the batch; keep a steady request stream so 5-minute entries do not expire.

## Cache diagnostics

When `cache_read_input_tokens` drops to 0, do not guess. Pass `diagnostics` on every turn (`previous_message_id: null` on the first, then the prior response `id`). The API compares request *structure* (hashes only; never raw prompt text) and returns the earliest divergence.

| `cache_miss_reason.type` | Fix |
| --- | --- |
| `model_changed` | Hold the model constant in a cached conversation |
| `system_changed` | Keep system byte-stable; move timestamps/IDs into the user turn |
| `tools_changed` | Fixed tool order + deterministic schema serialization |
| `messages_changed` | Treat history as append-only; echo assistant `content` and tool results verbatim |
| `previous_message_not_found` | You forgot `diagnostics` on the prior turn, wrong workspace, or fingerprint expired |
| `unavailable` | Another prompt-affecting param changed (`tool_choice`, thinking, `context_management`, `output_config`, beta headers), or the conversation is past the comparison horizon |

Combine with usage: diagnostics `null` + high cache reads = hit; `null` + zero reads = expired entry or under the minimum length; `*_changed` + zero reads = fix that cause first.

Limitations: short fingerprint retention, same org/workspace only, best-effort (never fails the request). Available on the Claude API and Anthropic-managed Google Cloud.

## Automatic-caching edge cases

- Last block already has the same TTL → no-op.
- Last block has a *different* TTL, or 4 explicit breakpoints already exist → 400.
- Last block is ineligible → API walks backward to the nearest eligible block; if none, caching is skipped (no error).
- Top-level `cache_control` is not supported on Amazon Bedrock `bedrock-runtime` (use explicit breakpoints).
- Do not call `client.beta.prompt_caching.messages` — caching is on `client.messages`.

## Checklist

- [ ] Stable prefix first; volatile suffix after the last breakpoint
- [ ] Prefix meets the per-model minimum; confirm with usage fields, not guesses
- [ ] Tool list order and JSON key order are deterministic
- [ ] TTL matches traffic cadence (5m if frequent, 1h if gappy or batched)
- [ ] `diagnostics` enabled while debugging misses
- [ ] Offline / eval / bulk jobs use Message Batches + shared 1h cache where possible
- [ ] Pre-warm uses `max_tokens: 0` and an explicit breakpoint on the shared prefix

## Pitfalls

- Interpolating `datetime.now()` or a request ID into the system prompt
- Editing earlier messages or splitting parallel `tool_result`s across user turns
- Switching `speed`, citations, web search, thinking, or effort mid-conversation
- Assuming a short prompt was cached (silent skip)
- Keying a pre-warm entry to the placeholder user message
- Letting batch results expire after 29 days, or assuming result order matches request order

## Sources

- https://platform.claude.com/docs/en/build-with-claude/prompt-caching.md
- https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-use-with-prompt-caching.md
- https://platform.claude.com/docs/en/build-with-claude/batch-processing.md