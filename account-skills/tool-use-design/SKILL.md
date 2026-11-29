---
name: "tool-use-design"
description: "Design reliable Claude tool-calling agents: detailed tool schemas, a correct agentic loop, parallel tool_result formatting, strict tool use, and programmatic tool calling from the code-execution sandbox. Use when defining tools, debugging tool_use / tool_result / is_error handling, enabling strict: true, reducing tool-result context bloat, or deciding whether allowed_callers and programmatic calling are a fit."
---

# Tool Use Design & Programmatic Calling

Design reliable Claude tool-calling agents: tight tool schemas, a correct agentic loop, parallel results, strict inputs, and programmatic calling from the code-execution sandbox. Use this skill when defining tools, debugging `tool_use` / `tool_result` formatting, enabling `strict: true`, reducing tool-result context bloat, or deciding whether `allowed_callers` / programmatic tool calling is a fit.

## The contract

You declare operations and their input/output shapes; Claude emits structured `tool_use` requests; **your code or Anthropic's servers** run them; results flow back as `tool_result`. The model never executes your side effects on its own.

Three buckets:

| Kind | Who runs it | When |
| --- | --- | --- |
| User-defined client tools | You (agentic loop) | Custom APIs, proprietary data, business logic |
| Anthropic-schema client tools (bash, text editor, computer/browser use) | You | Standard dev / desktop operations; schemas are trained-in |
| Server-executed tools (web search/fetch, code execution, tool search) | Anthropic | One request may iterate internally |

Use a tool when the task needs side effects, fresh/external data, a guaranteed-shape output, or a call into an existing system. Skip the tool round-trip for pure summarization, translation, or knowledge Q&A. If you are regex-parsing a decision out of prose, that decision should have been a tool call.

## Define tools well

Descriptions are the highest-leverage factor. For each tool, write at least 3–4 sentences covering: what it does, when to use and when not to, what every parameter means, and important caveats (including what it does *not* return).

Other rules:

- **Consolidate** related operations into one tool with an `action` parameter instead of `create_pr` / `review_pr` / `merge_pr`.
- **Namespace** names (`github_list_prs`, `slack_send_message`), especially with tool search.
- **Return high-signal results:** stable IDs (slugs, UUIDs), only fields the model needs next.
- **Ask for an explanation, not reasoning.** A parameter that requests the model's step-by-step thinking can trigger a `reasoning_extraction` refusal.
- For complex / nested / format-sensitive inputs, add schema-valid `input_examples` (~100 tokens for a flat example, ~200 if nested). Validate examples yourself; for some schema features (e.g. `pattern`) the API may skip the check.

`tool_choice`: default `auto`. `any` and `{"type": "tool", "name": "..."}` force a call on models that support it — but several current models (Fable 5.2 / 5.1, Mythos 5.2 / 5.1, Opus 5.5, Sonnet 5.5) return 400 for forced choice. There, use `auto` plus prompting and `strict: true`, or structured outputs for a fixed JSON response. Manual `thinking: {type: "enabled"}` also rejects forced choice. `none` is still valid.

## The client agentic loop

```
while stop_reason == "tool_use":
    run each tool_use (concurrently if independent and read-only)
    append the assistant message verbatim (full content)
    append ONE user message with a tool_result for EVERY tool_use (including failures)
    resend with the same tools array
```

Exit on any other `stop_reason` (`end_turn`, `max_tokens`, `stop_sequence`, `refusal`, `pause_turn`). For `pause_turn` (server-tool iteration cap), resend the conversation including the paused response.

Each `tool_use` has `id`, `name`, `input`. Computer/browser toolset members also have `toolset_name` — dispatch on both fields. Match results with `tool_use_id`.

**Errors:** always return a `tool_result` with `is_error: true` and an instructive message (`"Rate limit exceeded. Retry after 60 seconds."`, not `"failed"`). Cap retries. Do not drop a failed call. Server-tool errors arrive inside the server result block — you do not send `is_error` for those.

If a response mixes a client `tool_use` and a `server_tool_use` with no result yet, reply with **only** the client `tool_result`s; the API runs the server tool on the next request.

## Parallel tool use

On by default for Claude 4+. You choose execution order (parallel, sequential, or mixed). Return **all** results in a **single** user message, `tool_result` blocks before any text. Splitting results across user messages silently trains the model to stop calling tools in parallel.

Computer/browser batch actions must run **sequentially** and stop at the first failure (still return `is_error` results for the skipped calls).

To encourage parallelism, add a system instruction to invoke independent operations simultaneously. To disable, set `disable_parallel_tool_use: true` **inside** `tool_choice` (not top-level): with `auto`, at most one tool per response (text-only is still allowed); with `any`/`tool`, exactly one call.

## Strict tool use

Set `"strict": true` as a **top-level field on the tool definition** (not on `tool_choice`). Objects need `additionalProperties: false` and `required`. This uses grammar-constrained sampling so `tool_use.input` matches the schema (no `"2"` where an int is required). Same JSON Schema limitations as structured outputs.

Not accepted on computer/browser toolset entries. Incompatible with programmatic calling. First-request grammar compile adds latency; compiled grammars cache for 24 hours (invalidated if the schema *structure* or the tool *set* changes; `name`/`description` changes do not). Limits per request: 20 strict tools; 24 optional parameters across all strict + JSON-output schemas; 16 union/`anyOf` parameters. Prefer marking only critical tools strict.

## Programmatic tool calling (PTC)

Claude writes Python in the code-execution container that calls your tools as async functions (`asyncio.gather` for fan-out). Intermediate `tool_result`s stay out of the model context; only the final code output is added. No extra beta header: include `{"type": "code_execution_20260120", "name": "code_execution"}` and set `allowed_callers`.

```json
"allowed_callers": ["code_execution_20260120"]
```

Values: `["direct"]` (default), `["code_execution_20260120"]` (code only), or both. Prefer one or the other — not both — for clearer guidance. `allowed_callers` is **not a security boundary**; your client must still handle a direct `tool_use`. `code_execution_20260120` and `code_execution_20260521` are interchangeable as callers; response `caller` is always tagged `code_execution_20260120`.

Every `tool_use` includes `caller`: `{type: "direct"}` or `{type: "code_execution_20260120", tool_id: "<server_tool_use id>"}`.

**While a programmatic call is pending:**

- The user message must contain **only** `tool_result` blocks (no text).
- Result `content` must be a string or `text` blocks (no images/documents).
- The **container ID is required** on that request. Containers last 30 days (checkpointed after ~5 minutes idle). A pending call times out in the sandbox after **~4 minutes** — do not treat `expires_at` on the paused response as the deadline.

**Strong fit:** fan-out over many items, large results you can filter/aggregate in code, iterative search. **Weak fit:** strictly sequential “reason then call” steps, a few tiny calls (container overhead can exceed savings), tools that need a user in the loop. Internal evals: ~38% fewer billed input tokens on a 75-tool agent with no accuracy loss; 10–49 tool definitions often see 20–40% savings; sequential 1–2 call workflows may cost slightly more.

**Incompatible with:** `strict: true`, `disable_parallel_tool_use: true`, forced `tool_choice`, MCP connector tools, computer/browser toolsets, recursive `$ref` in `input_schema` (400 `Circular $ref detected`). `tool_choice` cannot name a tool whose `allowed_callers` omits `"direct"`.

Document result JSON shape in the tool description so Claude can `json.loads` it. Validate external tool results before they reach the sandbox (injection risk). Pricing follows code execution; programmatic tool results do not count as model input/output tokens.

## Checklist

- [ ] Each tool description states what / when / parameters / caveats (3–4+ sentences)
- [ ] Related actions are grouped; names are namespaced; results are lean
- [ ] Loop echoes full assistant `content` and returns one user message with every `tool_result`
- [ ] Failures use instructive `is_error: true`; retries are capped
- [ ] Parallel results are never split across user messages
- [ ] `strict: true` only on tools where a bad input would break production, with `additionalProperties: false`
- [ ] PTC used for fan-out / bulky results; pending replies are tool-result-only and include the container ID
- [ ] `allowed_callers` is not treated as an access-control mechanism

## Pitfalls

- One-line tool descriptions and bloated tool results
- Dropping a failed `tool_use` instead of returning `is_error`
- Teaching the model to stop paralleling by splitting results into multiple user turns
- Putting `strict` on `tool_choice`, or combining `strict` with PTC
- Adding text next to programmatic `tool_result`s, or missing the required container ID
- Asking a tool parameter to return the model's hidden chain of thought

## Sources

- https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use.md