---
name: "intentkit-tool-review"
description: "Review IntentKit (crestalnetwork/intentkit) code, especially toolsets under intentkit/tools/: fetch files, check rate limits, billing, input checks, network-request safety and error leaks, report by severity."
---

# IntentKit Tool Review

Review code from the IntentKit agent platform (github.com/crestalnetwork/intentkit), most often a toolset under `intentkit/tools/<toolset>/`. The user usually sends a GitHub folder link or pastes a file, often several in a row.

## Getting the code
- GitHub folder pages (`/tree/...`) are blocked for the fetch tool. Fetch raw files instead: `https://raw.githubusercontent.com/crestalnetwork/intentkit/main/<path>`.
- Start with the toolset's `__init__.py`; it lists the submodules to fetch next (usually `base.py` plus one file per tool).
- The fetch tool returns a summary, not the source, and may add its own opinions. Treat line-level details as unverified, ask the fetch prompt for exact quotes where it matters, and tell the user the review was based on summaries.
- For pasted files, save them locally and actually run the suspicious parts with small test cases (fake keys, fake data). The first line of pasted files is often cut off (e.g. a docstring starting with one quote); mention it once as probably a paste artifact.
- When several links arrive back to back, finish the ones in progress, report them together, then continue.

## How IntentKit is structured
- **Toolset package** (`intentkit/tools/<name>/__init__.py`): a module-level `toolset = ToolsetMeta(...)` (title, description, tags, `web3`, `wallet`, icon), a name-to-class map, a `_cache` of instances (tools are stateless), `async get_tools(tool_names, **_)`, and `available()` (usually checks a system API key such as `moralis_api_key` or `openrouter_api_key`; some always return True).
- **`ToolsetMeta`** (`intentkit/tools/meta.py`): frozen dataclass; `wallet=True` forces `web3=True`.
- **`IntentKitTool`** (`intentkit/tools/base.py`), the base every tool inherits:
  - `price: Decimal` (flat per-call price, default 1); metered tools call `report_tool_cost_usd(tool_call_id, usd)` and the engine bills that instead.
  - Rate limit helpers: `user_rate_limit_by_tool/category`, `global_rate_limit_by_tool/category` (Redis INCR then EXPIRE).
  - `team_only`: tools that sign or spend team assets are bound only for the owning team.
  - `get_context()` returns the `AgentContext` (agent_id, user_id, chat_id).
  - Persisted tool data: `get/save/delete_agent_tool_data`, `get/save_thread_tool_data`.
  - `handle_tool_error` returns `tool error: {e}` to the model.
- Network guard: `httpx_request_guard` is attached as an httpx request hook for outbound requests to untrusted URLs; its logic lives outside the toolsets.
- `scripts/` is not shipped in the PyPI package; scripts run from a repo checkout.

## Checklist (issues found repeatedly)

**Network requests to user/agent-supplied URLs**
- Is `httpx_request_guard` (or equivalent) applied, including on redirects? Does it check the resolved IP, not just the hostname (DNS rebinding)?
- Is the download capped while streaming? `response.text` / `.content` reads everything before any truncation.
- Is `timeout` bounded? `None` means wait forever in httpx.
- POST/PUT tools can send agent context anywhere if the agent is prompt-injected; consider `team_only` or a domain allowlist.

**Inputs**
- Values interpolated into URL paths (e.g. `f"/{address}/erc20/transfers"`) need format validation (`^0x[0-9a-fA-F]{40}$` for EVM addresses) or encoding.
- Numeric bounds: `limit`, `amount > 0`, slippage 0-10000 bps, durations.
- Truthiness bugs: `if value:` drops legitimate zeros (`from_block=0`).

**Cost and limits**
- Tools that spend a platform API quota with no rate limit and the default price.
- Metered tools: is the cost reported as soon as the provider charges, even if a later step (download, storage) fails? Are negative or NaN costs rejected?
- Rate limiter: INCR and EXPIRE must be atomic (pipeline with `EXPIRE ... NX`, or Lua), or a lost EXPIRE blocks the key forever. Prefix keys by type so tool and category limits can't collide.

**Errors and logs**
- Raw exception text or upstream response bodies returned to the model (`details: error_text`, `str(e)`): can leak URLs with keys or internal details, and can carry prompt injection back into the agent.
- Full exception text in logs: connection strings with passwords end up in logs.

**Correctness**
- Naive vs timezone-aware datetimes mixed in return values.
- Frozen dataclasses holding lists or dicts (still mutable, and unhashable).
- Money and prices parsed with `float`; prefer `Decimal`.
- Clients never closed; HTTP calls with no explicit timeout (aiohttp's default total is 5 minutes).
- Wrong or stale messages (e.g. "only supports synchronous" where it means asynchronous).

**Scripts that export keys** (e.g. `scripts/export_cdp_wallet_private_keys.py`): output file permissions (0600), no silent overwrite, confirmation before exporting, keys never printed or logged, `.gitignore` for the output.

## Report format
- One line per toolset with an overall risk level (high / medium / low).
- Findings most serious first, each with: what's wrong, the concrete consequence, and the fix (a short snippet when it's a few lines).
- Note what was done well when it's genuinely good.
- State what wasn't verified (summaries instead of source, code in files not fetched, dependencies not installed).
- Offer one next step: continue with the next file, or bundle fixes into a patch with tests and a pull request description.

## Related
- `security-compliance-audit` for a full-repo audit
- `what-could-break` before changing shared base classes like `IntentKitTool`
- `code-review` for general PR review