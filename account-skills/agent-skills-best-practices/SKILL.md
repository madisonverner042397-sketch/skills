---
name: "agent-skills-best-practices"
description: "Use when designing, auditing, or refactoring Agent Skills (SKILL.md) using progressive disclosure, frontmatter validation, degrees of freedom, and script/workflow best practices."
---

# Agent Skills Best Practices

Author concise, discoverable, reliable Agent Skills (`SKILL.md` + optional reference/script files) using progressive disclosure and verifiable workflows.

## Architecture: Three Levels of Loading
1. **Level 1 — Metadata (always loaded):** YAML `name` and `description` pre-load at startup so the agent knows *when* to trigger the skill.
2. **Level 2 — Instructions (loaded on trigger):** `SKILL.md` body is read only when the skill applies. Keep it **under 500 lines**.
3. **Level 3 — Resources & Scripts (loaded on demand):** Reference docs, templates, and executable scripts sit beside `SKILL.md` and consume zero context tokens until read or run.

## YAML Frontmatter Rules
- `name`: max 64 chars, lowercase letters/numbers/hyphens only, no XML tags or reserved words.
- `description`: max 1,024 chars, non-empty, no XML tags. Must state **both what the skill does and when to use it**, with specific trigger terms.

## Core Authoring Principles
1. **Concise is key:** The context window is shared. Omit background explanations the model already knows; challenge every paragraph for its token cost.
2. **Match degrees of freedom to task fragility:**
   - *High freedom* (short heuristics/steps): multiple valid approaches, context-dependent.
   - *Medium freedom* (templates or parameterized scripts): preferred pattern with some variation.
   - *Low freedom* (exact scripts/commands): fragile or deterministic operations (migrations, validation, PDF overlays).
3. **Progressive disclosure:** Put core workflow in `SKILL.md` and move bulky schemas, domain references, or examples into sibling files (e.g., `reference/finance.md`, `reference/sales.md`). Keep file references **one level deep** (no chains of `SKILL.md → a.md → b.md`), and add a Table of Contents to long reference files.
4. **Workflows & feedback loops:** For complex or quality-critical tasks, define explicit numbered steps plus a verify → fix → re-verify loop (e.g., run validator script or visually inspect rendered output before finishing).
5. **Avoid anti-patterns:**
   - No time-sensitive facts in main rules (quarantine legacy approaches under "Old patterns").
   - No Windows backslashes—always use forward slashes (`reference/guide.md`).
   - Don't offer too many equivalent options; pick one clear default.
   - Use consistent terminology throughout.

## Executable Scripts & Tool References
- **Solve, don't defer:** Utility scripts should handle edge cases and return clear errors instead of punting to the model.
- **Justify constants:** Explain any timeout, retry count, or threshold—no magic numbers.
- **Be explicit about execution intent:** Write *"Run `validate.py` to check fields"* (execute) vs. *"See `validate.py` for the algorithm"* (read).
- **Never assume packages are installed:** Explicitly state required packages or install commands.
- **Qualify MCP tool names:** Use `ServerName:tool_name` when referencing MCP tools.

## Quality Checklist Before Publishing
- [ ] `name` is lowercase-hyphenated, ≤64 chars
- [ ] `description` says what the skill does + when to use it with key trigger terms
- [ ] `SKILL.md` body is under 500 lines; large details split into 1-level-deep reference files
- [ ] Concrete examples and clear workflows with verification/feedback loops
- [ ] Forward-slash paths only; required dependencies explicitly listed
- [ ] Tested with at least 3 real usage scenarios across target models

---
Distilled from [Anthropic Agent Skills Overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) and [Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices).