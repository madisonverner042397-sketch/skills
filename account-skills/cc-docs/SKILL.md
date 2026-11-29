---
name: "cc-docs"
description: "Use when working with Claude Code CLI, plugins, hooks, MCP servers, skills, settings or any Claude Code feature - points to the official docs instead of guessing."
---

# Claude Code Docs

Adapted from the `working-with-claude-code` skill in obra/superpowers-developing-for-claude-code. The original bundled a snapshot of the official Claude Code docs in `references/`. This version reads those same files from GitHub, so nothing has to be installed locally.

**Docs base URL** (call it BASE):
`https://raw.githubusercontent.com/obra/superpowers-developing-for-claude-code/619c94d4c686daaf944e99f53ae7558861ed9cdc/skills/working-with-claude-code/references/`

To read a doc, WebFetch `BASE + <file>.md`. The snapshot can be out of date. If a detail matters (a setting name, a hook event, a CLI flag) and it might have changed, also check the current official Claude Code docs with WebSearch and go with the newer source.

## When to use

- Creating or configuring Claude Code plugins
- Setting up MCP servers
- Working with hooks (SessionStart, PreToolUse, etc.)
- Writing or testing skills
- Configuring Claude Code settings
- Troubleshooting Claude Code
- CLI commands, IDE integrations, CI/CD, networking, security or enterprise setup

## Quick reference

| Task | Read |
|------|------|
| Create a plugin | `plugins.md`, then `plugins-reference.md` |
| Distribute plugins | `plugin-marketplaces.md` |
| Set up an MCP server | `mcp.md` |
| Configure hooks | `hooks.md`, then `hooks-guide.md` |
| Write a skill | `skills.md` |
| Slash commands | `slash-commands.md` |
| Subagents | `sub-agents.md` |
| CLI commands | `cli-reference.md` |
| Configuration options | `settings.md` |
| Memory / CLAUDE.md | `memory.md` |
| Troubleshooting | `troubleshooting.md` |
| Getting started | `quickstart.md`, `setup.md` |

## All available files

overview, quickstart, setup, plugins, plugins-reference, plugin-marketplaces, skills, mcp, hooks, hooks-guide, slash-commands, sub-agents, settings, cli-reference, common-workflows, interactive-mode, headless, output-styles, statusline, memory, checkpointing, analytics, costs, monitoring-usage, data-usage, security, iam, network-config, terminal-config, model-config, llm-gateway, amazon-bedrock, google-vertex-ai, vs-code, jetbrains, devcontainer, github-actions, gitlab-ci-cd, third-party-integrations, legal-and-compliance, troubleshooting, migration-guide (each is `<name>.md`).

## Workflow

**Specific question:** pick the file from the table, fetch it, answer from what it says.

**Broad topic:** start at an entry point and drill down.
- Extending Claude Code: `plugins.md`, `skills.md` or `mcp.md`
- Configuration: `settings.md` or `setup.md`
- Integrations: the matching file (`vs-code.md`, `github-actions.md`, ...)
- Problems: `troubleshooting.md`

**Not sure where it lives:** fetch the 2–3 most likely files, or search the web for the official Claude Code docs page.

## Scope

This skill gives **documentation access**, not step-by-step workflows. For building plugins end to end, use `cc-plugin-dev`. For making plugins work in other AI assistants, use `multi-provider-plugins`.

## Red flags

If you catch yourself:
- Guessing a config file location → read `settings.md`
- Guessing an API or manifest shape → read the matching reference
- Unsure of a hook event name → read `hooks.md`
- Assuming a feature exists → check the docs first

**Read the docs before guessing.**