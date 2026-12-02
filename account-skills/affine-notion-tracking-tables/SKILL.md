---
name: "affine-notion-tracking-tables"
description: "Build tracking tables and simple charts for habits, budgets, logs or progress in AFFiNE or Notion: columns, totals, views, and when to move to a spreadsheet. Use for trackers and logs."
---

# Tracking Tables in AFFiNE or Notion

Set up tables for things the user logs over time: habits, spending, workouts, job applications, readings.

## Design
1. **One row = one event or item** (one day, one purchase, one application).
2. **Columns:** Date first, then the measured values, then context. Keep to what will actually be filled in.
3. **Consistent units and options:** e.g. Amount in dollars, Category from a fixed list.
4. **Summary:** decide what total or count answers the user's question ("spent this month", "days exercised this week").

## Example: job applications
| Date | Company | Role | Status | Next step | Link |
|---|---|---|---|---|---|
Status options: Applied / Interview / Offer / Rejected / No reply.

Always provide starter rows as CSV with the same headers.

## Totals and charts by tool
- **Notion:** the calculate row at the bottom of a column shows sum, average, count and more; filtered views give per-month totals; Notion's chart views (where available on your plan) can graph a database.
- **AFFiNE:** database columns are for entry and viewing; if your version lacks column totals, compute summaries outside.
- **Either:** when the user needs real formulas, pivots or charts, recommend a spreadsheet (or a Sheets artifact) and keep the notes app for the log itself. Say this plainly rather than forcing it.

## Doing the math
When the user shares their data and asks for totals, trends or averages, compute them with code and show the numbers, never estimate.

## Rules
- Date format consistent (YYYY-MM-DD sorts correctly).
- Don't track what won't change a decision.
- Review the table weekly: is anything never filled in? Remove that column.