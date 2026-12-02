---
name: "cc-plugin-dev"
description: "Use when creating, modifying, testing, releasing or maintaining Claude Code plugins - workflows, structure rules and patterns for the full plugin lifecycle."
---

# Developing Claude Code Plugins

Adapted from the `developing-claude-code-plugins` skill in obra/superpowers-developing-for-claude-code. It condenses the official docs into steps you can act on, with working examples. Its reference files and examples live on GitHub. WebFetch them from:

`REPO = https://raw.githubusercontent.com/obra/superpowers-developing-for-claude-code/619c94d4c686daaf944e99f53ae7558861ed9cdc/`

- `REPO/skills/developing-claude-code-plugins/references/plugin-structure.md` - directory layout, file formats, component syntax
- `.../references/common-patterns.md` - which plugin pattern to use, with examples
- `.../references/polyglot-hooks.md` - cross-platform (Windows/macOS/Linux) hook wrapper
- `.../references/troubleshooting.md` - debugging guide
- `REPO/examples/simple-greeter-plugin/` - minimal plugin (one skill)
- `REPO/examples/full-featured-plugin/` - every component type, including `run-hook.cmd`

For the official docs, use the `cc-docs` skill.

## When to use

- Creating a plugin from scratch
- Adding skills, commands, hooks or MCP servers to a plugin
- Setting up a dev marketplace for local testing
- Fixing plugin structure problems
- Releasing, versioning and distributing a plugin

## Workflow

### 1. Plan
- What problem does it solve, for whom, and which components does it need?
- Pick a pattern (`common-patterns.md`): single skill, MCP + guidance, command collection, or full platform.
- Look at the examples.

### 2. Create the structure
```bash
mkdir -p my-plugin/.claude-plugin my-plugin/skills
```
`.claude-plugin/plugin.json` (required):
```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "What your plugin does",
  "author": {"name": "Your Name"}
}
```
Dev marketplace, `.claude-plugin/marketplace.json`:
```json
{
  "name": "my-dev",
  "plugins": [{"name": "my-plugin", "source": "./"}]
}
```

### 3. Add components
Track them in a task list (skill, command, hooks, README, install test). For syntax see `plugin-structure.md`. For when to use each one, see `common-patterns.md`.

### 4. Test locally
```
/plugin marketplace add /path/to/my-plugin
/plugin install my-plugin@my-dev
```
Restart Claude Code, then test each piece. Skills: ask for a matching task. Commands: run them. MCP: check the tools show up. Hooks: trigger the event.
Iterate: uninstall → change → install → restart.

### 5. Debug
See `troubleshooting.md`. The usual causes:
- Wrong directory structure
- Hardcoded paths (use `${CLAUDE_PLUGIN_ROOT}`)
- Claude Code not restarted
- Scripts not executable

### 6. Release and distribute
1. Write a README: what it does, install steps, usage, components.
2. Bump `version` in `plugin.json` (semver) and update CHANGELOG.md.
3. Commit, tag and push:
```bash
git commit -am "Release v1.2.1: <summary>"
git tag v1.2.1 && git push origin main && git push origin v1.2.1
```
4. Pick a distribution method:
   - **Direct GitHub:** users run `/plugin marketplace add your-org/your-plugin-repo`.
   - **Marketplace repo** (best for collections): a `.claude-plugin/marketplace.json` with `owner` and `plugins` entries whose `source` is `{"source": "url", "url": "https://github.com/your-org/your-plugin.git"}`, plus `version` and `description`. Update it on every release.
   - **Private/team:** in the team's `.claude/settings.json`, add `"extraKnownMarketplaces": {"team-tools": {"source": {"source": "github", "repo": "your-org/plugins"}}}`.
5. Test a fresh install from the published source, then uninstall.
6. Announce it, and watch for issues.

## Critical rules

1. **`.claude-plugin/` holds only manifests** (`plugin.json`, optionally `marketplace.json`). Skills, commands and hooks go at the plugin root.
2. **Use `${CLAUDE_PLUGIN_ROOT}`** for every path in config: hooks, MCP servers, scripts.
3. **Paths in `plugin.json` are relative** and start with `./`.
4. **Scripts must be executable** (`chmod +x`).

## Best practices

Start simple. Test often (install → test → uninstall → change). Copy patterns from working plugins. Follow existing conventions. Document clearly. Version with semver.

```
Plan → Create → Add → Test → Debug → Release → Maintain
```
**The correct path is the fast path.**