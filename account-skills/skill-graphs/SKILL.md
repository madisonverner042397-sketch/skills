---
name: "skill-graphs"
description: "Organize a multi-file skill's reference material as a linked graph: per-file frontmatter descriptions, wikilinks in prose, an INDEX.md entry point and maps of content. Use when a skill folder outgrows one SKILL.md."
---

# Skill Graphs

A skill graph is a set of small markdown files inside a skill folder, connected with `[[wikilinks]]`. Each file holds one complete idea, and the links between them let an agent read only the paths a task needs instead of loading everything.

Triggers include: skill graph, wikilinks, knowledge graph, connected skills, MOC, map of content, "my SKILL.md is too long", organizing a skill's `references/` folder.

## Where this applies
This is for skills that live as folders on disk, such as a skills catalog repo (`packages/<area>/<skill>/`), a project's `.claude/skills/`, or any tool that follows the Agent Skills layout with `references/`, `scripts/` and `assets/`. A skill saved through a single-file proposal card has only SKILL.md; for those, keep the content in one file and use the "Small skill" row below.

## When to build one

| Skill state | Action |
|---|---|
| Small skill, SKILL.md under ~300 lines | No graph. Use clear headings. |
| 1–2 reference files | Add frontmatter descriptions to them; link from SKILL.md |
| 3–5 reference files | Add `references/INDEX.md` + frontmatter + wikilinks |
| 6+ reference files | Full graph: INDEX.md plus maps of content for clusters |
| Draws on another skill's knowledge | Add cross-skill links in SKILL.md |

## Primitives
1. **Wikilinks in prose**: written inside sentences, so each link says why to follow it.
2. **Frontmatter `description`**: lets the agent decide whether to open a file without reading it.
3. **`references/INDEX.md`**: the entry point that groups nodes and points attention.
4. **Maps of content (MOCs)**: small hub files that organize a cluster of 5+ related nodes.
5. **Cross-skill links**: `[[other-skill:node]]` connects graphs across skills.

## Progressive disclosure
```
SKILL.md          → says when to open references/INDEX.md
INDEX.md          → scan node descriptions, pick relevant paths
node frontmatter  → confirm relevance
wikilinks         → follow only the connections this task needs
full node         → deep-read what's needed
```

## Node format
```markdown
---
description: "One line: what this node covers and when to read it"
connections: [related-node-a, related-node-b]
---

# Node Title

Content with links woven in. Before changing retry settings, read
[[failure-modes]] to see which errors are safe to retry; the actual
config keys are in [[configuration]].
```
Rules:
- `description` is required and should be specific enough to decide relevance.
- `connections` lists direct neighbors for tools that traverse programmatically.
- Each node is readable on its own, without following links.
- One idea per node; split a file that covers two unrelated things.

## Link resolution

| Syntax | Resolves to |
|---|---|
| `[[node-name]]` | This skill's `references/node-name.md` |
| `[[skill-name:node-name]]` | Another skill's `references/node-name.md` |
| `[[skill-name:]]` | Another skill's `SKILL.md` |

Wikilinks aren't standard markdown. If the files will also be read on GitHub or by tools that don't resolve them, add a relative markdown link alongside on first mention: `[[configuration]] ([configuration.md](configuration.md))`, or state the convention once at the top of INDEX.md.

## INDEX.md template
```markdown
---
description: "Index of the <skill-name> reference graph. Start here."
---

# <Skill Name> Reference Index

One paragraph on the domain and how the pieces fit.

## Core concepts
- [[architecture]]: components, data flow, boundaries
- [[common-patterns]]: recurring situations and standard responses

## Techniques
- [[debugging-flow]]: step-by-step investigation, built on [[architecture]]
- [[optimization]]: tuning guided by [[common-patterns]]

## Related skills
- [[other-skill:]]: when the task also involves X
```

## Building a graph
1. **Inventory** the skill folder: list every file in `references/` with a one-line summary of what it actually contains.
2. **Split and merge**: break files that mix topics; merge near-duplicates so each fact has one home.
3. **Add frontmatter** (`description`, `connections`) to every node.
4. **Write INDEX.md**, grouping nodes by theme with a short reason for each.
5. **Weave links** into the prose of each node where the relationship is real, and add the reverse link from the target.
6. **Point SKILL.md at it**: add a short section saying when to open `references/INDEX.md`, and keep SKILL.md itself focused on the workflow.
7. **Add MOCs** for any cluster of 5+ nodes, and link the MOC from INDEX.md.
8. **Validate** (below).

## Map of content example
```markdown
---
description: "Map of the incident-response nodes and the order to use them"
connections: [common-alerts, debugging-flow, runbook, escalation]
---

# Incident Response

- [[common-alerts]] says what went wrong
- [[debugging-flow]] says how to investigate
- [[runbook]] gives step-by-step procedures
- [[escalation]] says when to bring in others

Typical path: alert fires → match it in [[common-alerts]] → if unknown, use
[[debugging-flow]] → follow the [[runbook]] → [[escalation]] if stuck.
```

## Validate
Run from the skill folder:
```bash
# Every node has a description
for f in references/*.md; do head -5 "$f" | grep -q '^description:' || echo "missing description: $f"; done

# Broken local links
grep -oh '\[\[[^]:]*\]\]' references/*.md SKILL.md | sort -u | tr -d '[]' | while read n; do
  [ -f "references/$n.md" ] || echo "broken link: [[$n]]"; done

# Orphans (not linked from anywhere)
for f in references/*.md; do n=$(basename "$f" .md); [ "$n" = INDEX ] && continue
  grep -lq "\[\[$n\]\]" references/*.md SKILL.md || echo "orphan: $n"; done
```
Cross-skill links (`[[skill:node]]`) need checking against the other skill's folder by hand.

## Growing the graph over time
Pairs with the `postmortem` skill:

| Postmortem finding | Graph action |
|---|---|
| Instructions led me wrong | Fix the node in place |
| Learned something new | New node, linked from INDEX and its neighbors |
| Solved a reusable problem | Example node, linked from the relevant technique |
| Wrote reusable code | Add to `scripts/`, link from technique nodes |
| Node never helps | Remove from INDEX; consider deleting |

## Anti-patterns

| Anti-pattern | Why it fails | Instead |
|---|---|---|
| Bare link lists with no context | Agent can't tell why to follow | Put links in sentences that give the reason |
| Missing descriptions | Agent must open every file | Frontmatter on every node |
| Orphan nodes | Never found | Link every node from INDEX or a MOC |
| Circular-only links | Agent loops without reaching action | Make paths end in actionable nodes |
| One giant INDEX.md | Defeats progressive disclosure | Split into MOCs past ~20 nodes |
| Same content in two nodes | They drift apart | One home per fact; link to it |
| Graph for a small skill | Overhead with no benefit | Headings in one SKILL.md |

## Related
- `add-to-my-skills` for bringing a finished skill into the catalog repo
- `postmortem` for deciding what to add to the graph after a session
- `agent-skills-spec` for validating the folder layout against the spec