---
name: "affine-notion-task-management"
description: "Set up and run to-do lists and task trackers in AFFiNE or Notion: task fields, a CSV or checklist to import, daily triage, and progress tracking. Use for to-dos and task tracking."
---

# Task Management in AFFiNE or Notion

Help the user capture tasks, track progress, and keep the list trustworthy.

## Pick the right size
| Need | Use |
|---|---|
| A short personal list | Checklist in a doc/page |
| Tasks with dates, status, owners | A task database |
| Tasks that move through stages | Database + Kanban view (see `affine-notion-kanban`) |

## Task database fields (keep it lean)
| Field | Type | Notes |
|---|---|---|
| Task | Title | Verb-first, specific ("Email landlord about heater") |
| Status | Select | To do / Doing / Done (add Blocked only if used) |
| Due | Date | Only real deadlines |
| Priority | Select | High / Medium / Low |
| Project | Select or text | Notion: can be a relation to a Projects database |
| Notes | Text | Optional |

Hand the starter rows over as CSV (Task,Status,Due,Priority,Project) so the user can import or paste them.

## Building it
- **AFFiNE:** type `/database` (or `/table`), add the fields as properties, set Status as a select. Add a Kanban view grouped by Status if useful. AFFiNE has no Calendar view, so sort or filter by Due instead.
- **Notion:** create a database (`/database`), or import the CSV (Import > CSV). Add views: Table (all), Board by Status, Calendar by Due, and a filtered "Today" view (Due is on or before today, Status is not Done).

## Running it
- **Daily (5 min):** pick at most 3 must-dos; move finished items to Done; reschedule or delete stale ones.
- **Weekly:** clear Done, review anything overdue twice (rescope, delegate or drop), add next week's tasks.
- Turn vague items into next actions: "Taxes" becomes "Download T4 from employer portal".

## Rules
- One task = one concrete action. Big items go to `affine-notion-project-planning`.
- Dates only for real deadlines; fake dates make the list ignorable.
- Report progress from the data (count done vs total), never estimated.