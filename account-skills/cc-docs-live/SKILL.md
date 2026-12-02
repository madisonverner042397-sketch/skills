---
name: "cc-docs-live"
description: "Use when working with Claude Code CLI, plugins, hooks, MCP servers, skills, settings or any Claude Code feature: fetch the live official docs instead of guessing."
---

# Claude Code Docs (Live)

## Overview

Answer Claude Code questions from the official documentation, fetched live, instead of from memory. Claude Code changes often; config paths, hook names, manifest fields and CLI flags drift. No local copy is kept, so the docs are always current and nothing needs updating.

**Always consult the official documentation before guessing.**

## When to Use

- Creating or configuring plugins or marketplaces
- Setting up MCP servers
- Configuring hooks
- Writing or testing skills
- Settings, permissions, environment variables, model config
- CLI commands and flags, slash commands, subagents, memory (CLAUDE.md)
- Troubleshooting Claude Code

## How to Fetch

Every page is Markdown at:

```
https://code.claude.com/docs/en/{page}.md
```

Fetch with WebFetch (or `curl -s` where the shell has network). Ask the fetch prompt for the exact section you need, and quote exact field names, paths and flags from the result.

## Quick Reference

| Task | Page(s) |
|------|---------|
| Overview | `overview` |
| Install / advanced setup | `setup` |
| Settings & file locations | `settings` |
| Permissions | `permissions` |
| Environment variables | `env-vars` |
| Model configuration | `model-config` |
| Hooks | `hooks` (reference), then `hooks-guide` |
| Skills | `skills` |
| Plugins | `plugins/overview`, then `plugins/manifest-reference`, `plugins/cli-reference` |
| Plugin marketplaces | `plugins/create-marketplace`, `plugins/marketplace-reference` |
| MCP servers | `mcp-quickstart`, then `mcp` |
| CLI commands & flags | `cli-reference` |
| Slash commands | `commands` |
| Subagents | `sub-agents` |
| Memory / CLAUDE.md | `memory` |
| Sessions | `sessions` |
| Agent SDK | `agent-sdk/overview` |
| Troubleshooting | `troubleshooting` |

Page names move. If a URL 404s or the topic isn't listed, fetch the index first:

```
https://code.claude.com/docs/llms.txt
```

and pick the page from there. Never invent a URL beyond one fetch attempt.

## Workflow

1. **Specific question** → pick the page from the table → fetch → answer from it, citing the page.
2. **Broad topic** → start with the overview page for that area (`plugins/overview`, `skills`, `mcp-quickstart`, `settings`) → then the reference page.
3. **Unsure where it lives** → fetch `llms.txt`, scan titles, then fetch the best match.
4. **Docs disagree with what you remember** → the docs win; say what changed.

## Red Flags

- Guessing a config file location → fetch `settings`
- Guessing a hook event name or payload → fetch `hooks`
- Guessing plugin.json / marketplace.json fields → fetch the manifest or marketplace reference
- Guessing a CLI flag → fetch `cli-reference`
- "I think it works like…" about any feature → fetch first

## What This Skill Does NOT Do

- It is a documentation lookup, not a step-by-step build guide.
- It does not keep or update a local docs copy.

---
Adapted from "working-with-claude-code" in Superpowers by Jesse Vincent (MIT License),
https://github.com/obra/superpowers