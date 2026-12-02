---
name: "affine-notion-mind-mapping"
description: "Connect related ideas and concepts as a mind map in AFFiNE or Notion: central topic, branches, cross-links, delivered as Mermaid or an outline to paste. Use for mind maps and concept maps."
---

# Mind Mapping in AFFiNE or Notion

Show how ideas connect, from one central topic outward.

## Build the map
1. **Center:** one topic or question, in a few words.
2. **Main branches:** 3-7 major themes. Fewer, clearer branches beat many thin ones.
3. **Sub-branches:** details under each theme, 2-3 levels deep at most.
4. **Cross-links:** note where ideas on different branches affect each other; these are often the insight.
5. **Gaps:** mark branches that are thin or unknown as open questions.

## Output formats
Give both, so it works in either app:

**Mermaid mind map** (renders in AFFiNE's Mermaid block and in Notion code blocks set to Mermaid):
````markdown
```mermaid
mindmap
  root((Central topic))
    Branch A
      Detail A1
      Detail A2
    Branch B
      Detail B1
```
````
Mermaid mind maps can't draw cross-links; list those separately, or use a `flowchart` instead when cross-links matter.

**Indented outline** (works anywhere, and as toggles in Notion):
```markdown
- Central topic
  - Branch A
    - Detail A1
```

## In the app
- **AFFiNE:** paste the Mermaid into a Mermaid block, or build the map by hand in Edgeless mode: a central note, notes for branches, connectors between them, and colors per branch. Edgeless suits maps you'll keep rearranging.
- **Notion:** paste the Mermaid into a code block and set the language to Mermaid (preview shows the diagram), or use nested toggle lists for a collapsible outline.

## Rules
- Keep labels short (1-4 words); put explanations in linked notes.
- Use the user's concepts and wording; don't pad branches with generic filler.
- Check the Mermaid is valid: consistent indentation, no special characters like parentheses in plain labels.