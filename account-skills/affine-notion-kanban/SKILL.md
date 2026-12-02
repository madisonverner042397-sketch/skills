---
name: "affine-notion-kanban"
description: "Set up and run Kanban boards in AFFiNE or Notion: columns (To do, Doing, Done), WIP limits, card format, and a weekly board review. Use for Kanban planning."
---

# Kanban Planning in AFFiNE or Notion

Visualize work as cards moving through stages, and keep it flowing.

## Set up
1. **Columns = real stages of work.** Start simple: To do, Doing, Done. Add a stage only when work actually waits there (e.g. Waiting on someone, Review).
2. **WIP limit on Doing:** usually 2-3 cards for one person. When Doing is full, finish before starting.
3. **Card format:** verb-first title; inside, the definition of done, due date if real, owner.
4. **Backlog vs To do:** keep a Backlog for someday items so To do only holds what's next.

## Build it
- **AFFiNE:** insert a database (`/database`), add a Status select with the column names, then switch or add a Kanban view grouped by Status. Drag cards between columns; click + in a column header to add a card.
- **Notion:** create a database with a Status property and add a Board view grouped by Status. Use Notion's Status property type for To do / In progress / Complete groups.
- Provide starter cards as CSV: Title,Status,Due,Owner.

## Running the board
- **Daily:** move cards; anything stuck in Doing more than 2-3 days gets a note on what's blocking it.
- **Weekly review:** clear Done (archive or filter out), pull the next cards from Backlog, check Waiting items and chase them.
- **Signals to act on:** Doing is always full (too much started), cards bounce back (unclear definition of done), a column keeps growing (bottleneck there).

## Rules
- The board reflects reality; update it rather than working around it.
- One card = one deliverable. Split big cards.
- Don't add columns for every nuance; each column must change what someone does.