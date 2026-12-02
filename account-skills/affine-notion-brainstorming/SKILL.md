---
name: "affine-notion-brainstorming"
description: "Generate and arrange ideas visually in AFFiNE's Edgeless canvas or Notion: diverge, cluster, rank and pick next steps, with sticky-note-ready output. Use for brainstorming sessions."
---

# Brainstorming in AFFiNE or Notion

Run a brainstorm that ends in decisions, not just a pile of ideas.

## Steps
1. **Frame the question** as "How might we...?" with any constraints (budget, time, audience).
2. **Diverge:** generate many ideas fast, no judging. Mix in prompts that break habits:
   - Reverse it: how would we make this worse? Then flip each answer.
   - Borrow: how would another field solve this?
   - Remove a constraint, then add it back.
   - Extremes: the cheapest version, the most premium version.
   Aim for 20+; include the user's own ideas first, then add.
3. **Cluster:** group ideas into 3-6 themes and name each theme.
4. **Converge:** score the top ideas on impact and effort (1-5 each). Quick wins = high impact, low effort.
5. **Decide:** pick 1-3 ideas, each with a first concrete step and an owner.

## Output for the canvas
Give ideas as short sticky-note text (under ~8 words each), grouped by theme:
```markdown
## Theme: <name>
- Idea
- Idea
```
Then a scoring table:
| Idea | Impact (1-5) | Effort (1-5) | Next step |
|---|---|---|---|

## In the app
- **AFFiNE:** switch the doc to Edgeless mode (Cmd/Ctrl+Shift+E on a keyboard, or the mode toggle). Add one note per idea, drag them into theme groups, draw frames around themes, and connect related ideas with connectors. Edgeless is the strongest tool for this.
- **Notion:** there is no free-form canvas. Use a Board view with Theme as the grouping property (one card per idea), or columns of toggles. For a true canvas, use AFFiNE or a whiteboard app.

## Rules
- Separate generating from judging; don't critique during step 2.
- Keep the user's ideas visible and credited, not replaced by yours.
- End with chosen ideas and next steps, or say plainly that none is ready and what's missing.