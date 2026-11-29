---
name: "long-horizon-context"
description: "Keep long-running Claude conversations and agents inside the context window using on-demand or threshold compaction, context editing (clear tool results / thinking), and complementary levers (tool search, programmatic tool calling, prompt caching). Use when history approaches the context limit, quality degrades as turns accumulate, old tool_result blocks crowd the window, or you need to choose among compaction, context-management edits, and other context-pressure strategies."
---

# Long-Horizon Context Management

Keep long-running Claude conversations and agents inside the context window without writing your own summarizer. Use this skill when an agent loop is growing toward the context limit, quality is degrading as history lengthens, old tool results are crowding the window, or you need to choose among compaction, context editing, prompt caching, tool search, and programmatic tool calling.

Compaction **summarizes** older turns into a signed `compaction` block. Context editing **clears** old tool results or thinking blocks (it does not summarize). Prefer compaction as the primary long-horizon strategy; use context editing when you need surgical clearing.

## Choose a compaction mode

Prefer **on-demand compaction** wherever it is available (`compact-2026-09-04`, top-level `compaction` parameter). Threshold compaction (`compact-2026-01-12` inside `context_management.edits`) is for when you want the API to compact inside an ordinary request.

| | On-demand | Threshold | Your own summarizer |
| --- | --- | --- | --- |
| Who decides when | You send a compaction request | API, when input tokens hit your trigger | You |
| What you send back | The signed block **first** in `messages`, replacing summarized turns | Append the full response as usual; the API drops content before the block | Your summary as a message |
| Recent turns word-for-word | Yes (keep-recent-turns option) | Yes, by pausing after compaction and reinserting | Yes |
| Background | Yes | No (runs inside the triggering request) | Yes, in your code |
| Preserved thinking in kept turns | Yes, if conditions hold | No — strip thinking or drop on prefix mismatch | No — fails the prefix check |
| Combine with `context_management` on the *same* request | No | Threshold *is* a `context_management` edit | n/a |

You cannot combine the on-demand `compaction` parameter with `context_management` on one request.

## On-demand compaction

Send the beta header on the compaction request **and** on every later request that carries the signed block. Check model support via the Models API `capabilities.compaction`.

```python
response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=8192,  # caps the whole call, including thinking — allow several thousand
    betas=["compact-2026-09-04"],
    compaction={"type": "summarize"},  # optional instructions: up to 16,384 chars, replaces the default prompt entirely
    system=system,  # must match the rest of the conversation
    tools=tools,    # must match, or preserved thinking in kept turns becomes invalid
    messages=messages,
)
# stop_reason == "compaction" and content is a single signed compaction block (no reply)
```

Then put that block first in `messages`, drop the turns it summarized, and continue the conversation after it. To compact again, send `compaction` once more; the new block summarizes the old summary plus everything after it — keep only the newest block.

**When to compact:** after a completed turn, compare last-response `input_tokens + output_tokens` (plus `cache_read_input_tokens` and `cache_creation_input_tokens` if you use prompt caching) to a limit below the model's context window. Or use the token-counting endpoint.

**Custom `instructions`:** say what the summary must retain (entity names, open tasks) and tell the model **not to call tools**.

### Missing summary (`stop_reason` is not `"compaction"`)

A failed summarization is still HTTP 200 with empty `content`. Check `stop_reason` before looking for the block; you can continue uncompacted and retry later.

| `stop_reason` | What to do |
| --- | --- |
| `max_tokens` | Resend with a larger `max_tokens` |
| `model_context_window_exceeded` | Shorter `instructions` or fewer messages |
| `tool_use` | Resend with instructions not to call tools |
| `refusal` / `end_turn` | Continue without a summary |

Common 400s: `compaction_block_misplaced` (summarized messages still sit in front of the block — the block must come first). Transient `compaction_unavailable` (529) → retry.

**Keep recent turns:** compact only the older prefix; send the latest turns after the block, word for word.

**Background:** request the summary while the conversation continues on full history, then swap the block in when it arrives. Keep thinking valid while the summary is built (same `system`/`tools`).

## Threshold compaction

Beta header `compact-2026-01-12`. Add `{"type": "compact_20260112"}` to `context_management.edits`. Defaults: trigger `{"type": "input_tokens", "value": 150000}` (minimum 50,000); `pause_after_compaction: false`.

**Critical:** append `response.content` (the full content array, not just the text) on every turn. The `compaction` block must be preserved or the API cannot replace prior history on the next request.

Same-model summarization only (no cheaper summarizer option). If `tools` are defined, the model may call a tool during the internal summary; you then get a `compaction` block with `content: null`. Set `instructions` that forbid tool calls.

## Context editing (clear, don't summarize)

Beta `context-management-2025-06-27`. Applied **server-side** before the prompt reaches Claude — keep the full history locally; do not sync to the edited view. On models with preserved thinking, server-side edits never invalidate thinking; client-side edits to earlier turns can.

```python
client.beta.messages.create(
    ...,
    betas=["context-management-2025-06-27"],
    context_management={"edits": [
        {"type": "clear_tool_uses_20250919"},
        {"type": "clear_thinking_20251015", "keep": {"type": "thinking_turns", "value": 1}},
    ]},
)
```

**Tool-result clearing (`clear_tool_uses_20250919`)** — default trigger 100,000 input tokens; keep the 3 most recent tool use/result pairs; oldest first. Options: `trigger` (`input_tokens` or `tool_uses`), `keep`, `clear_at_least` (skip if too few tokens would be cleared — important because clearing **invalidates the prompt-cache prefix**), `exclude_tools`, `clear_tool_inputs` (default `false` keeps the original tool-call args).

**Thinking-block clearing (`clear_thinking_20251015`)** — overrides model defaults (newer Opus/Sonnet/Haiku/Fable/Mythos keep prior thinking; older models keep only the in-progress turn). If you run across model classes, set `keep` explicitly. Kept thinking preserves the cache; clearing it invalidates the cache from that point.

Inspect `response.context_management.applied_edits` (also on the streaming `message_delta` event). Preview post-edit token counts with the token-counting endpoint using the same `context_management`.

Do **not** pass `compact_20260112` when you meant these clearing strategies — that type is threshold compaction.

## The four context-pressure levers

| Lever | What it reduces | When |
| --- | --- | --- |
| Tool search | Tool definitions loaded up front | 10+ tools, most unused each turn |
| Programmatic tool calling | `tool_result` round-trips in the model context | Chains that can run as one script |
| Prompt caching | *Cost* of repeated definitions (not the token count) | Stable tool list across many requests |
| Context editing | Stale `tool_result` / thinking blocks | Long conversations where early results no longer matter |

Suggested rollout: (1) cache tool definitions from day one — the 25% write markup pays back on the second hit; (2) add tool search at 10+ tools; (3) add context editing once early results go stale; (4) add programmatic calling for repetitive multi-call batches; (5) compact when the *conversation* itself is too long to keep verbatim.

## Checklist

- [ ] On-demand compaction is the default; threshold only if you want in-request automatic triggers
- [ ] Always echo full `response.content`, including `compaction` blocks
- [ ] After on-demand compact, the block is first in `messages` and summarized turns are gone
- [ ] `system` and `tools` stay identical across compact / continue if you rely on preserved thinking
- [ ] Custom summarization instructions forbid tool calls
- [ ] Context editing: set `clear_at_least` so cache breaks are worth it; exclude high-value tools
- [ ] Token estimate includes cache-read and cache-write tokens, not just `input_tokens`

## Pitfalls

- Extracting only the text string from a response and dropping the compaction block
- Combining on-demand `compaction` with `context_management` on the same request
- Leaving summarized messages in front of the on-demand block (`compaction_block_misplaced`)
- Assuming threshold compaction preserves thinking in reinserted turns
- Clearing tool results without `clear_at_least`, constantly paying cache-write costs
- Relying on per-model thinking-keep defaults when routing across model classes

## Sources

- https://platform.claude.com/docs/en/build-with-claude/compaction.md
- https://platform.claude.com/docs/en/build-with-claude/compaction-on-demand.md
- https://platform.claude.com/docs/en/build-with-claude/compaction-threshold.md
- https://platform.claude.com/docs/en/build-with-claude/compaction-background.md
- https://platform.claude.com/docs/en/build-with-claude/compaction-keep-recent-turns.md
- https://platform.claude.com/docs/en/build-with-claude/compaction-thinking-blocks.md
- https://platform.claude.com/docs/en/build-with-claude/context-editing.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context.md