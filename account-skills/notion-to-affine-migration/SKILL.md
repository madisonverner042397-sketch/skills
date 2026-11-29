---
name: "notion-to-affine-migration"
description: "Move information from Notion to AFFiNE and rebuild what doesn't transfer: inventory, Notion export, AFFiNE import, verification checklist, and fixes for relations, formulas and views."
---

# Tool Migration: Notion to AFFiNE

Move a Notion workspace (or part of it) into AFFiNE without losing anything important.

## 1. Inventory first
List what's being moved and how it's used:
| Page / database | Size | Uses relations, rollups or formulas? | Views used | Shared with others? | Priority |
|---|---|---|---|---|---|
Decide what to leave behind (old, unused) rather than migrating everything.

## 2. Check fit before moving
Notion features that may not carry over or have no AFFiNE equivalent:
- Relations, rollups and formulas (AFFiNE databases have no equivalent)
- Calendar, Timeline and List views (AFFiNE has Table and Kanban; Gallery in newer versions)
- Synced blocks, linked database views, buttons, automations
- Comments, page history, page-level permissions
- Some embeds and integrations

If a database depends on these, either simplify it or keep it in Notion. Say so up front.

## 3. Export from Notion
Open the page (or workspace settings for everything), choose Export, select the format AFFiNE's importer expects (the HTML/zip export works with AFFiNE's Notion import), turn on **Include subpages**, and download the .zip. Large workspaces can take a while; export in parts if needed. This works from a phone browser, though a computer is easier.

## 4. Import into AFFiNE
In AFFiNE, use Import (from the new page options or the All docs/pages area) and choose the Notion .zip. Recent versions convert Notion databases into AFFiNE databases. Markdown import is a fallback for plain pages. Use a cloud workspace if the content must sync across devices.

## 5. Verify (don't skip)
For each priority item, check:
- [ ] Page count matches; nested pages are in the right place
- [ ] Headings, lists, checkboxes, tables, code blocks intact
- [ ] Images and file attachments present (open a few)
- [ ] Internal links point to the AFFiNE copies, not notion.so
- [ ] Databases: rows, property values and select options correct
- [ ] Dates and times correct (time zones)

## 6. Rebuild what didn't transfer
- Relations: replace with `@` doc links or a shared Select property.
- Formulas/rollups: compute in a spreadsheet or drop if unused.
- Calendar/Timeline: use Due date sorting/filters, a Kanban by status, or Mermaid `gantt` for timelines.
- Templates: recreate as template docs to duplicate.

## 7. Cut over
Run both tools in parallel for 1-2 weeks, then mark the Notion pages read-only or archived. Keep the export .zip as a backup.

## Rules
- Don't delete anything in Notion until verification passes.
- Report what didn't transfer, item by item, rather than calling the migration complete.
- Importer behavior changes between AFFiNE versions; test on a small page first.