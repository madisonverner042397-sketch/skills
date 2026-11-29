---
name: "blind-unknown-unknowns"
description: "Use when scoping a project, entering an unfamiliar domain, writing a risk register, estimating novel work, or when a plan lists only risks the planner already thought of."
---

# Unknown Unknowns

## Overview

The knowledge matrix comes from 1960s aerospace and defense risk practice ("unk-unks", documented from 1968 and common at NASA). Rumsfeld made it famous in a February 2002 briefing and credited NASA's William Graham. The Johari Window (Luft & Ingham, 1955) is a similar 2x2 developed separately.

| | We know it | We don't know it |
|---|---|---|
| **We know we know/don't** | Known knowns (facts) | Known unknowns (open questions) |
| **We don't know we...** | Unknown knowns (unexamined assumptions, tacit knowledge) | **Unknown unknowns** (surprises nobody modeled) |

Risk registers only ever contain known unknowns, by definition. The two bottom cells are where projects die: **unknown knowns** (assumptions so deep nobody wrote them down) and **unknown unknowns** (categories nobody has imagined). You can't list either one directly; both give way to *indirect* hunting.

## When to Use

- A risk list looks complete (it's complete for the top row only)
- Novel work with no precedent in your own history
- After planning, before committing ("what kind of thing haven't we considered?")
- After a surprise: work out which cell it came from, to fix the process and not just the instance

## The Procedure: hunting each cell

1. **Known unknowns**: list the open questions and give each one an action and a date. This is cheap; do it fully.
2. **Unknown knowns** (digging up assumptions): finish the sentence "this plan works as long as ___" ten times. The last three are the deep, tacit ones the plan rests on. Also explain the plan to an outsider: everything you have to explain that "goes without saying" is an unknown known coming to the surface.
3. **Unknown unknowns** (indirect only):
   - **Look at similar projects**: what surprised OTHER people doing similar work? Their unknown unknowns can become your known ones for free.
   - **Sweep categories**: walk a fixed list (people, dependencies, legal, security, data, timing, money, environment) asking "what haven't I even thought about here?" A checklist can't contain your surprise, but it can point your attention at dark corners.
   - **Fresh eyes**: someone outside the plan reviews it cold. Outsiders don't share your filter (see blind-red-team for setting this up).
   - **Budget for what's left**: whatever survives the hunt, set aside an explicit buffer for surprise (Flyvbjerg: add uplifts based on similar projects; don't rely on optimism).

## Common Mistakes

- Claiming a complete risk register. The honest closing line is "plus a remainder we can't list, covered by buffer X."
- Trying to brainstorm unknown unknowns directly. Five more minutes of the same mind produces the same categories. Change the *mind* (an outsider) or the *data* (similar projects), not the effort.
- Ignoring unknown knowns because unknown unknowns sound scarier. In many post-mortems the cause is "we all assumed...", not a true black swan.