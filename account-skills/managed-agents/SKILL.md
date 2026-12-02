---
name: "managed-agents"
description: "Use when building with Anthropic Managed Agents: agents, sessions, environments, built-in tools, budgets, and multiagent orchestration."
---

# Managed Agents

Build with **Claude Managed Agents**: you define an agent and an environment, start a session, and the service runs the tool loop, sandbox, and event history. Use this skill for sessions, cloud or self-hosted environments, built-in tools, budgets, and multiagent orchestration.

## When to use it

Best for long-running (minutes to hours) tool work, a managed cloud sandbox or a self-hosted sandbox/service, stateful filesystems and history, and cron-style [scheduled deployments](https://platform.claude.com/docs/en/managed-agents/scheduled-deployments). You do not build your own agent loop or tool runner.

**Beta:** every Managed Agents endpoint needs `managed-agents-2026-04-01` (the SDK sets it). Access is on by default for API accounts. MCP tunnels and “dreaming” are a tighter research preview (request access). Managed Agents is **not** Zero Data Retention or HIPAA BAA eligible, except **self-hosted** Managed Agents where you store the data. You can delete sessions and uploaded files at any time. Thinking is always on; the agent definition has no `thinking` field—steer with `effort` on the model object. Per-message effort is not available (override the session model instead).

## Core concepts

| Concept | Role |
| --- | --- |
| **Agent** | Model, system prompt, tools, MCP servers, skills (versioned; create once, reference by ID) |
| **Environment** | Where sessions run: Anthropic cloud sandbox or self-hosted sandbox |
| **Session** | A running instance in an environment, doing one task |
| **Events** | User turns, tool results, status; streamed as SSE. The service keeps the history |

Flow: create agent → create environment → start session → send events / stream results → steer or interrupt with more user events.

## Sessions

Create with an `agent` ID and `environment` ID. A string agent ID uses the **latest** version; pass `{type: "agent", id, version}` to pin. `type: "agent_with_overrides"` changes model / system / tools / mcp_servers / skills for **that session only** (full replace, no merge). `model` cannot be cleared (`agent_model_required`). Clearing `tools` is a 400 if skills remain (skills need `read`). Clearing `mcp_servers` is a 400 if `tools` still references an `mcp_toolset` for those servers. A model override also replaces `effort` and `inference_geo` (omit geo to fall back to the workspace default; validated against `allowed_inference_geos`).

`initial_events` (max **50**; `user.message` and `user.define_outcome` only) can start the loop in the create call (`running` immediately). Events are not echoed on create; list events to see them. Validation is all-or-nothing (no session if any event fails). Rejected: >1 define_outcome, define_outcome without a rubric, >100 file-sourced `document` blocks, body > **32 MB** (413). `system.message` is not accepted here (unlike scheduled deployments). Confirmation / tool_result / interrupt events are not allowed at create.

Optional `budget` at **create only** (`type: "limit"`, `max_list_cost.amount` as a string of US cents, e.g. `"125"` = $1.25, `currency: "USD"`). It is a hard ceiling on list-price spend; enforcement is between model requests, so the crossing request can finish slightly over. At the cap the session goes idle with `budget_reached`. You can later change or remove a budget, but you cannot add one to a session created without it.

Pass `vault_ids` if MCP tools need stored OAuth credentials (Anthropic refreshes tokens). Creating a session without `initial_events` still starts provisioning the sandbox so the first tool call does not wait on it.

## Environments

`POST /v1/environments` with `config.type: "cloud"` (or self-hosted). Example networking: `"type": "limited"` plus `allow_package_managers: true` if you also set `packages` (apt, cargo, gem, go, npm, pip—installed in alphabetical order; 400 if packages are set without that flag on limited networking). Each **session** gets its **own** sandbox instance; sessions do not share files even if they use the same environment. Environments persist until archived or deleted and are **not versioned**—keep your own change log. Use `ant apply environment.yaml` and commit `claude-lock.json` so later applies update the same environment.

## Tools

Include `agent_toolset_20260401`. Default tools: `bash`, `read`, `write`, `edit`, `glob`, `grep`, `web_fetch`, `web_search`. Disable or configure via `configs` (by `name`); each can set a `permission_policy` (run, confirm, or server-evaluated). Output over **100,000 characters** (~25k tokens) is written to a sandbox file; the model gets a preview and path. Skills require `read`. Custom tools and MCP toolsets are configured on the agent; see the tools and permission-policy pages for details.

## Orchestration

In the agent’s `multiagent` block (`multiagent_20261001`), you can combine:

- **Subagents:** the agent delegates; each subagent has a persistent **session thread** (follow-ups allowed). Delegation is **one level deep**. At most **25** child threads at a time (idle included; advisor and workflow-run threads don’t count). All agents share the sandbox, filesystem, and vault credentials, not conversation history.
- **Dynamic workflows:** the agent writes a program the server runs in the background; it cannot follow up on a run’s threads (they are archived at the end of the run). Set a session budget—every agent in a run uses tokens.
- **Advisor:** the primary thread consults another model mid-turn (billed at the advisor’s rates). Only the primary thread can do this.

By default `subagents` and `workflows` are on, with `inline_agents` on. Predefined agents are ones you already created and list (`id`, optional `version`, or `"type": "self"` for copies; session overrides apply to `self` copies). The subagent and workflow lists are **separate**. If you disable inline agents, that list must be non-empty or you get a 400. Tell the agent in the system prompt when to use a workflow run.

## Checklist

- [ ] Send `anthropic-beta: managed-agents-2026-04-01` (or use the SDK)
- [ ] Pin agent versions for production sessions; use overrides only when a one-off change is intended (full replace)
- [ ] Attach a `budget` at create if spend must be capped
- [ ] Seed with `initial_events` or send a user event after create; stream the event API
- [ ] Match environment networking to `packages`; don’t assume sessions share a filesystem
- [ ] Configure tool `permission_policy` for bash / web / custom tools
- [ ] For multiagent: list predefined agents, cap child threads, and set a session budget

## Pitfalls

- Assuming ZDR or HIPAA coverage on Anthropic-hosted Managed Agents
- Merging tool lists in an override (it replaces the whole list)
- Adding a budget after create, or relying on the cap as an exact cent stop
- Passing tool_result / interrupt events in `initial_events`
- Disabling inline agents with an empty predefined list
- Expecting to set `thinking` on the agent (use `effort` on `model`)

## Sources

- https://platform.claude.com/docs/en/managed-agents/overview.md
- https://platform.claude.com/docs/en/managed-agents/sessions.md
- https://platform.claude.com/docs/en/managed-agents/environments.md
- https://platform.claude.com/docs/en/managed-agents/tools.md
- https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration.md