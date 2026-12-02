---
name: "thinking-and-effort"
description: "Use when configuring Claude adaptive or extended thinking, effort levels including per-message effort, preserved thinking and prefix checks, steering thinking, or controlling reasoning cost."
---

# Thinking and Effort

Configure Claude thinking (adaptive vs. legacy extended), `output_config.effort`, preserved thinking / prefix checks, steering, and cost control. Use this skill when turning thinking on or off, debugging a 400 around `thinking` or prefix mismatches, changing effort mid-conversation, or bounding thinking spend.

## Adaptive vs. extended thinking

Thinking tokens are billed as output, count toward `max_tokens`, and arrive in `thinking` blocks (with a `signature`) *before* text. The visible `thinking` text is a **summary**, never the raw chain of thought. `display` controls what you see, not what you pay:

- `"omitted"` (default on Claude 5 / Fable / Mythos / Haiku 5.5 and similar): empty `thinking` field; `signature` still present. Faster time-to-first-text when streaming.
- `"summarized"`: readable summary (default on Claude 4.6 and earlier).
- `"updates"` (beta, header `thinking-display-updates-2026-08-18`): omitted reasoning text, but progress-update summaries between tool calls are visible.

On Claude 5+ and Mythos Preview, thinking is already on (`type: "adaptive"`). On Opus 4.8 / 4.7 / 4.6 and Sonnet 4.6, thinking is off until you set `thinking: {"type": "adaptive"}`. Do **not** pass `adaptive` as an `effort` value; it is a thinking *mode*.

Manual extended thinking (`thinking: {"type": "enabled", "budget_tokens": N}`) is **legacy**. Claude 4.7 and later reject it with a 400. On 4.6 it is deprecated. It remains the only mode on Opus 4.5, Sonnet 4.5, Haiku 4.5, and some Claude 4 / 4.1 models (where `type: "adaptive"` is a 400). Budget rules: minimum **1,024**; must be **less than** `max_tokens` (except interleaved manual mode, where the budget can span the whole assistant turn); cannot combine with `max_tokens: 0` cache pre-warming. The budget is a target, not a hard cap; `max_tokens` is the ceiling. Track actual reasoning with `usage.output_tokens_details.thinking_tokens` (on streams, only the final `message_delta`).

Migrate by dropping `budget_tokens`, setting `thinking: {"type": "adaptive"}`, and steering depth with `output_config.effort`. Adaptive mode interleaves thinking between tool calls automatically (no `interleaved-thinking-2025-05-14` header).

### Turning thinking off

| Model family | How to reduce / disable |
| --- | --- |
| Fable / Mythos / Opus 5.5 / Mythos Preview | `"disabled"` is a 400. Lower `effort` instead. |
| Sonnet 5.5 | `"disabled"` is a 400. Use `thinking: {"type": "between_tools"}` at `high` or below (turns off *up-front* thinking; progress updates still appear). 400 at `xhigh`/`max`. |
| Opus 5 / Haiku 5.5 | `"disabled"` works at `high` or below; 400 at `xhigh`/`max`. |
| Sonnet 5 | `"disabled"` turns thinking off. |
| Extended-only models | Omit or `"disabled"`; use `type: "enabled"` + budget to turn it on. |

Check `capabilities.thinking.types.disabled.supported` and `.between_tools.supported` on the Models API. Managed Agents always configures thinking itself (no `thinking` field on the agent).

## Effort

Set `output_config.effort`. Levels: `low`, `medium`, `high`, `xhigh`, `max` (not every model that has `max` has `xhigh`). Defaults: **`medium`** on Opus 5.5 and Haiku 5.5; **`high`** on other effort-capable models. Setting the default is the same as omitting the field. Effort is **soft guidance** for *all* output (text, tool calls, and thinking), not a token budget. Lower effort → fewer, terser tool calls; Claude may still think on hard problems, just less.

Start at the model default; sweep on your evals. At `high` and above, set a large `max_tokens`. On Opus 4.5 (extended-only + effort), set both effort and `budget_tokens`.

**Mid-conversation.** Prefer **per-message effort** (beta header `mid-conversation-output-config-2026-07-01`) over changing top-level `output_config.effort` (which can invalidate the prompt cache). Append a `role: "system"` message with empty `content` and the new `output_config.effort`; leave the top-level value unchanged; keep that message in place. The new level starts on the next `user` turn that has *new* input (`tool_result`-only turns do not count). On Bedrock `InvokeModel`, send the beta in the body’s `anthropic_beta` array. Not available on Managed Agents (override the session model instead). Cannot change mid-conversation on Sonnet 5.5 with `between_tools`, or Haiku 5.5 with thinking `"disabled"`.

## Preserved thinking and prefix checks

Pass thinking blocks (including empty omitted ones and `redacted_thinking`) back **unmodified**. Within a tool-use turn this is required. The API bills input only for blocks actually shown to the model.

Keep-all models (Opus 4.5+, Sonnet 4.6+, Haiku 5.5, Fable/Mythos, Mythos Preview) retain prior-turn thinking in context. Last-turn-only models (earlier Opus/Sonnet, Haiku through 4.5) auto-strip older blocks. Override with `clear_thinking_20251015`. Unreadable blocks after a model/account switch are dropped with no error and no bill. Some models’ blocks are account-bound (Fable 5.2, Mythos 5.2, Sonnet 5.5, Haiku 5.5).

On preserved-thinking models, a **prefix check** compares `system`, `tools`, and earlier messages (the block’s prefix) plus an unbroken run of thinking blocks. Make the integration append-only: (1) echo assistant turns exactly, (2) freeze `system`/`tools` for the conversation, (3) put updates in a *new* message at the end. Dates in the system prompt that change at midnight will fail the check; append the date instead.

Does **not** count: `model`, `effort`, `max_tokens`, `tool_choice`, `metadata`, `thinking.display`, JSON key order, `cache_control`, unreferenced `defer_loading` tools, compaction/context-editing of what Claude *reads*.

Default failure behavior (header unset): Fable 5.2 / Mythos 5.2 / Mythos 5.1 → 400; Fable 5.1 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5 → 400 *or* 200 with invalid blocks reaching the model. Message Batches with the setting unset get no error (blocks may be dropped). Beta `thinking-binding-controls-2026-08-01` adds `thinking.block_binding.prefix_mismatch_behavior`: `"error"` | `"drop_block"` | unset, plus `input_transformations` in the response. Sending this with thinking off is a 400. After a `"bound to a different conversation"` 400, use `"drop_block"` on *that* conversation to recover (dropping thinking has a quality/cost cost; don’t apply globally).

## Steering and cost

Order of levers: (1) `effort`, (2) prompt guidance only if triggering is still wrong, (3) `max_tokens` as the hard cap. Prompting “think less” is unreliable on Sonnet 5.5, Haiku 5.5, and Fable 5.2 at `medium`+; lower effort (or per-message effort) instead. Measure trigger rate, tokens, latency, and quality before shipping prompt steering.

`max_tokens` caps thinking + text **per request**, not a whole tool-use turn. If you see `stop_reason: "max_tokens"`, raise the cap or lower effort. You are billed for full internal reasoning even when `display` is `"omitted"`. Changing thinking mode, `budget_tokens`, or top-level effort can miss the cache; per-message effort does not. Prefer a 1-hour cache TTL for long thinking sessions. SDK clients require streaming when `max_tokens` > 21,333 (client-side only). For thinking above ~32k tokens/request, use Message Batches.

**Incompatible / 400:** non-default (and, from API version `2026-10-21`, *any*) `temperature` / `top_p` / `top_k` on current models; prefills on 4.6+; forced `tool_choice` with manual extended thinking, and on several 5.x / Fable / Mythos models always. Use `tool_choice: "auto"` with strict tools or structured outputs.

## Checklist

- [ ] Use adaptive thinking + `effort` on models that support it; reserve `budget_tokens` for extended-only models
- [ ] `max_tokens` large enough for thinking + answer; stream above 21,333
- [ ] Echo thinking / `redacted_thinking` / signatures unchanged; keep history append-only
- [ ] Change mid-conversation effort with a trailing system message + beta header, not a top-level swap
- [ ] Handle both prefix-check 400 and silent 200 (`input_transformations`); set `"error"` if you need a single behavior
- [ ] Confirm billed thinking via `usage.output_tokens_details.thinking_tokens`, not visible text

## Pitfalls

- Passing `adaptive` as an effort level, or `type: "enabled"` on Claude 4.7+
- Trying `thinking: {"type": "disabled"}` on Opus 5.5 / Fable / Mythos, or on Sonnet 5.5 (use `between_tools`)
- Assuming every assistant turn starts with a thinking block
- Editing the system prompt, tools, or earlier turns on preserved-thinking models
- Filtering only `type == "thinking"` and dropping `redacted_thinking`
- Stripping thinking when switching models (the API already drops unreadable blocks)

## Sources

- https://platform.claude.com/docs/en/build-with-claude/thinking.md
- https://platform.claude.com/docs/en/build-with-claude/extended-thinking.md
- https://platform.claude.com/docs/en/build-with-claude/effort.md
- https://platform.claude.com/docs/en/build-with-claude/effort-per-message.md
- https://platform.claude.com/docs/en/build-with-claude/preserved-thinking.md
- https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks.md
- https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost.md