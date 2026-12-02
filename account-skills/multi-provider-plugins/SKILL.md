---
name: "multi-provider-plugins"
description: "Use when making Claude Code plugins or skills work in other AI coding assistants (Codex, OpenCode, etc.) - shared-skills architecture, adapters, tool mappings and bootstrap patterns."
---

# Multi-Provider Plugin Architecture

Based on PR #10 of obra/superpowers-developing-for-claude-code, with its provider details corrected (checked Nov 2026). The idea: keep **one shared skills library**, and add a thin **adapter per provider** instead of maintaining separate codebases. For Claude Code-only work, use `cc-plugin-dev`.

**Provider APIs change fast.** Before writing adapter code, check the current docs for each target (WebSearch / WebFetch):
- OpenCode tools: https://opencode.ai/docs/tools · plugins: https://opencode.ai/docs/plugins
- Codex skills: https://developers.openai.com/codex/skills
- Claude Code hooks/plugins: the `cc-docs` skill

The PR's reference files (`https://raw.githubusercontent.com/obra/superpowers-developing-for-claude-code/619c94d4c686daaf944e99f53ae7558861ed9cdc/skills/multi-provider-plugins/references/`) are fine for the architecture ideas. **Don't copy their tool names, OpenCode plugin code, Codex CLI adapter or SessionStart script**: those are wrong or out of date. See "Known errors in the PR" below.

## When to use

- You want your skills to work in Claude Code **and** other assistants
- You're targeting OpenAI Codex, OpenCode or similar tools
- You need provider adapters or tool mappings
- You're designing a shared skills architecture

## Core idea

One canonical `skills/<name>/SKILL.md` folder, using the open Agent Skills format (`name` + `description` frontmatter, optional `scripts/`, `references/`, `assets/`). Claude Code, Codex and OpenCode all read that format natively now. So most of the "adapter" work is getting each tool to *find* the folder, not translating the skill.

```
your-plugin/
├── .claude-plugin/       # Claude Code: plugin.json, marketplace.json
├── skills/               # SHARED: one copy, read by every provider
│   └── <skill>/SKILL.md
├── hooks/                # Claude Code hooks (optional)
├── .opencode/            # OpenCode adapter (optional plugin, install notes)
└── docs/INSTALL-*.md     # Per-provider install steps
```

## Discovery per provider

| Provider | How it finds skills |
|---|---|
| Claude Code | Plugin's `skills/` folder, or `~/.claude/skills/` / `.claude/skills/` |
| Codex | Native. Scans `.agents/skills` from the working directory up to the repo root, plus user/admin/system locations. Follows symlinks. Plugins can also bundle skills. |
| OpenCode | Native `skill` tool loads `SKILL.md` files from its skill folders (check the docs for current paths) |

An install step is often just a symlink or copy of `skills/` into the provider's location, or packaging it as that provider's plugin. Native discovery means you usually **don't** need a custom skill-loader CLI or a hand-maintained skill list.

## Tool mapping

Prefer writing skills in **intent language** ("find all test files", "read the config", "track progress in a task list") rather than tool names. Then no mapping is needed. Where you must name tools:

| Claude Code | OpenCode | Codex |
|---|---|---|
| `Read` | `read` | shell (e.g. `cat`, `sed -n`) |
| `Write` / `Edit` | `write` / `edit` (some models get `apply_patch`) | `apply_patch` |
| `Bash` | `bash` | shell |
| `Glob` / `Grep` | `glob` / `grep` | shell (`rg`, `find`) |
| `WebFetch` / `WebSearch` | `webfetch` / `websearch` (websearch may need enabling) | web search if enabled; check config |
| `TodoWrite` | `todowrite` | `update_plan` |
| `Task` (subagents) | `task` | check current docs |
| `Skill` | `skill` | native skills (`$skill-name` or automatic) |

The Codex column is the least certain. Verify against current Codex docs before relying on it.

## Bootstrap / context injection

Only needed if you want extra always-on instructions beyond native skill discovery.

- **Claude Code**: a `SessionStart` hook. Stdout from SessionStart is added as context. For JSON output, use `{"hookSpecificOutput": {"hookEventName": "SessionStart", "additionalContext": "..."}}`. A top-level `"message"` key is **not** read. Quote `${CLAUDE_PLUGIN_ROOT}` in `hooks.json`. Use the polyglot `run-hook.cmd` from `cc-plugin-dev` for Windows. Check for `jq` before using it.
- **OpenCode (v1 plugin API)**: export an async plugin function that returns hooks. To add system text:
  ```js
  export const MyPlugin = async (ctx) => ({
    "experimental.chat.system.transform": async (_input, output) => {
      output.system.push(bootstrapText)
    },
  })
  ```
  It runs before each model call, so keep the text short. OpenCode's v2 plugin API replaces this with `ctx.session.hook("context", ...)`. Target the version your users run.
- **Codex**: put always-on rules in `AGENTS.md`. Skills load natively.

Keep injected text short (under ~2,000 tokens). It's paid for every session or every call.

## Critical rules

1. Never duplicate skills: keep one canonical copy in `skills/`.
2. Write skills in intent language. Map tool names only when unavoidable.
3. Lean on each provider's native skill discovery before building loaders.
4. Use `${CLAUDE_PLUGIN_ROOT}` (quoted) in Claude Code hooks.
5. Verify every provider-specific API against current docs. They move monthly.

## Shadowing priority

Users should be able to override plugin skills: project skills > personal skills > plugin skills. Each provider handles name clashes differently (Codex, for example, doesn't merge two skills with the same name). Pick unique, prefixed skill names to avoid surprises.

## Known errors in the PR (don't copy)

- OpenCode tool names `read_file`/`write_file`/`shell`/`search`/`update_plan` → the real names are `read`/`write`/`edit`/`bash`/`glob`/`grep`/`todowrite`.
- The PR claims OpenCode has no web access. It has `webfetch` and `websearch`.
- The PR claims OpenCode subagents are only `@mention`. It has a `task` tool.
- The OpenCode plugin example uses a `{name, version, hooks}` default export and a string-in/string-out transform. Wrong shape.
- The Codex custom CLI + manual AGENTS.md skill loader is superseded by native skills. Its Codex tool names are invented.
- The SessionStart script prints `{"message": ...}`, which Claude Code doesn't read as context. It also writes warnings to stderr as JSON and assumes `jq` is installed.
- The `lib/skills-core.js` frontmatter parser splits on `:` and breaks on multi-line or quoted YAML. Use a real YAML parser.

## Do / don't

**Do:** test on every target provider, document each provider's limits, detect features rather than providers, keep adapters thin.
**Don't:** put provider-specific code in skills, assume every tool exists everywhere, or trust tool names from memory or old docs.

```
Design → Build (Claude Code first) → Verify provider docs → Wire up discovery → (Optional) inject context → Test on each → Document installs
```