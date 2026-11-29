---
name: "affine-notion-workflow-design"
description: "Design repeatable systems for everyday work in AFFiNE or Notion: map the steps, turn them into templates, checklists and database views, then test and refine. Use for routines and SOPs."
---

# Workflow Design in AFFiNE or Notion

Turn something the user does repeatedly into a system that's quicker and harder to get wrong.

## Steps
1. **Pick one recurring task** (weekly review, invoicing, job applications, content posting).
2. **Map it as it really happens:** trigger, each step, who does it, tools used, where it goes wrong or waits.
3. **Simplify before systematizing:** cut steps that add nothing; combine steps done together.
4. **Build the pieces:**
   - **Template** for the document each run creates (pre-filled headings and checklist).
   - **Checklist** of steps, with the error-prone ones marked.
   - **Database** if each run produces an item to track (e.g. one row per invoice), with a Status that mirrors the steps.
   - **Views** that show what needs attention ("Due this week", "Waiting on client").
5. **Test it once** on a real run; note friction.
6. **Refine** after 2-3 runs; then write it down as the standard way.

## Workflow spec
```markdown
# Workflow: <name>
**Trigger:** when it starts · **Frequency:** · **Owner:**
## Steps
1. Step (tool, time) [!] if error-prone
## Template / database used
## Done when
## Common problems and fixes
```

## In the app
- **Notion:** database templates (auto-filled pages for each new row), repeating templates for recurring pages, buttons that insert blocks or create pages, and database automations on paid plans. Check what the user's plan includes.
- **AFFiNE:** keep template docs to duplicate, a database with a Status per step and a Kanban view, and a checklist at the top of each run's doc. Automation is limited, so keep the manual steps short.
- For reminders, use the phone's Reminders or Calendar.

## Rules
- Design around how the user actually works, not an idealized process.
- Automate only steps that are stable; automating a broken process makes it fail faster.
- Keep it small enough to maintain.