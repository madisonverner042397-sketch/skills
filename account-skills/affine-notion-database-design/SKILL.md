---
name: "affine-notion-database-design"
description: "Design databases for structured information in AFFiNE or Notion: entities, properties and types, relations, views, plus a CSV to import. Accounts for AFFiNE's narrower database features."
---

# Database Design in AFFiNE or Notion

Turn "I want to keep track of X" into a database that stays useful.

## Steps
1. **What questions must it answer?** List 3-5 ("Which bills are due this month?", "Which books haven't I started?"). Design for those.
2. **One database per kind of thing** (tasks, contacts, books). Don't mix kinds in one table.
3. **Properties:** only what a question needs. Pick the right type:

| Data | Type |
|---|---|
| Name/title | Title |
| Fixed choices | Select (one) / Multi-select (several) |
| Dates | Date |
| Amounts | Number (set currency format if money) |
| Done or not | Checkbox |
| Links | URL |
| Long notes | Text, or the row's page body |

4. **Views:** one per recurring question (a filter + sort), not one per mood.
5. **Starter data:** provide 3-5 example rows as CSV with headers matching the property names.

## Know the tool's limits
| Feature | Notion | AFFiNE |
|---|---|---|
| Views | Table, Board, Calendar, Timeline, Gallery, List | Table, Kanban; Gallery in newer versions |
| Relations between databases | Yes | No equivalent; link docs instead |
| Rollups and formulas | Yes | No equivalent; compute outside or by hand |
| Rows open as full pages | Yes | Rows can link to docs; properties sync to the doc's info |
| CSV import | Yes (Import > CSV) | Paste or import via Notion/Markdown routes; check your version |

If the design needs relations, rollups or formulas, say so and recommend Notion for that database, or simplify the design for AFFiNE.

## Deliverable
A short spec: purpose, questions, property table (name, type, options), views (name, filter, sort, grouping), and the starter CSV.

## Rules
- Fewer properties beat many half-filled ones.
- Select options are agreed up front; inconsistent spellings break filters.
- Don't store the same fact in two places.