---
name: "affine-notion-project-planning"
description: "Break a large project into phases, milestones and next actions in AFFiNE or Notion: goal, scope, risks, task breakdown as a database, and a review rhythm. Use for planning projects."
---

# Project Planning in AFFiNE or Notion

Turn a big, fuzzy project into a plan the user can actually work from.

## Gather (one batch of questions, only what's missing)
- What does "done" look like? Deadline? Budget or hours available? Who else is involved?

## Plan page structure
```markdown
# <Project name>
**Goal:** one sentence, measurable ("Move into new apartment by Feb 1")
**Done when:** 2-4 checkable criteria
**Out of scope:** what this project will not include
**Deadline:** YYYY-MM-DD · **Owner:** <name>

## Phases and milestones
| Phase | Milestone (checkable) | Target date |
|---|---|---|

## Risks
| Risk | Likelihood | Impact | What we'll do |
|---|---|---|---|

## Next actions (this week)
- [ ] ...

## Decisions log
- YYYY-MM-DD: decision and why
```

## Breaking work down
1. Split the project into 3-6 phases in time order.
2. Give each phase one milestone you can check off.
3. Break each phase into tasks of a few hours or less, each starting with a verb.
4. Mark dependencies ("can't book movers until lease signed").
5. Work backward from the deadline; add buffer for anything outside the user's control.
6. Only the current phase needs detailed tasks; later phases can stay rough.

## In the app
- **AFFiNE:** one doc for the plan; a database for tasks with Phase, Status and Due properties, plus a Kanban view by Status. Use Edgeless mode for a visual phase map if the user thinks visually.
- **Notion:** a Projects page with a Tasks database; add a Phase property, a Timeline view by Due for the schedule, and a Board by Status. For several projects, relate Tasks to a Projects database.

## Review rhythm
Weekly: what finished, what slipped and why, next week's actions, risks that changed. Update the plan rather than keeping a separate status note.

## Honesty rules
- Don't invent durations or costs; ask, or label estimates as estimates.
- Flag a deadline that doesn't fit the work, with the numbers, instead of quietly compressing tasks.