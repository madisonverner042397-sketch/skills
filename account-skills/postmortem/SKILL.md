---
name: "postmortem"
description: "Run a session postmortem: trace every correction and wasted loop, audit the skills used (or that should have been), and propose concrete skill fixes or new skills. Use for '/postmortem', 'what did we learn?', or at the end of a long session."
---

# Postmortem — Session Learning

Turn a session's mistakes and discoveries into skill improvements so they don't repeat. Run when the user asks (`/postmortem`, "what did we learn?", "retro this session") or offer it at the end of a long session.

## Depth

| Session | Depth |
|---|---|
| Quick fix, under ~10 messages | Steps 1–2. If no mistakes and nothing new, say so in one line and stop. |
| Normal (10–50 messages) | All steps |
| Long or multi-task | All steps; also check whether any skill should have triggered and didn't |

## Step 1: Trace the conversation

Read the whole session (use `read_conversation` with `"current"` for turns no longer in context). For every user correction, repeated instruction, or wasted loop, add a row:

| # | What I did wrong | What the user said | Root cause | Skill fix |
|---|---|---|---|---|
| 1 | Wrote to main | "never commit to main" | Didn't check branch | git-commit: add branch check |

Rules:
- The user had to say something twice → two rows (the first correction didn't stick).
- Went down a wrong path for 3+ turns → one row even without an explicit correction.
- Row count = the session's **mistake score**. Report it.
- Be honest and specific; don't pad, don't minimize.

A score of 0 still goes to Step 2: zero mistakes doesn't mean nothing was learned.

## Step 2: Audit each skill

For every skill that was used, and every skill that should have been, ask:

| # | Question | If yes |
|---|---|---|
| 1 | Did the instructions lead me wrong or miss a step? | **TUNE** the SKILL.md section |
| 2 | Did I learn something the skill doesn't say? | **GROW**: add it to the skill |
| 3 | Did I solve a problem worth keeping as an example? | **GROW**: add a short worked example |
| 4 | Did I write a command or script I'll need again? | **GROW**: add it, parameterized |
| 5 | Did the user phrase the request in a way the description wouldn't catch? | **TUNE** the description's trigger wording |
| 6 | Did a skill fail to trigger when it should have? | **TUNE** that skill's description |
| 7 | Did a skill make things worse or add nothing? | **RETIRE**: recommend the user delete it |

Produce the change plan (always include this table):

| Skill | Q# | Action | Change |
|---|---|---|---|
| ffmpeg | 1 | TUNE | Probe duration before computing fade-out start |
| (new) | — | NEW | Pattern seen 3 times: X |

A **new skill** needs the same pattern 3+ times. For a one-off, grow an existing skill instead.

## Step 3: Apply the changes

Skills are saved by proposing them; files on disk are a read-only cache, so don't edit them.

- **TUNE / GROW an existing skill:** read its current SKILL.md, then call `propose_skills` with `kind: "improvement"`, `target: <skill name>`, and `edits` (exact `old_string` → `new_string`). Rewrite the relevant section in place; don't append a note at the bottom, where it may never be read. Put new rules at the top of the section they govern.
- **Trigger fix:** change the `description` field in the same proposal.
- **NEW skill:** call `propose_skills` with `kind: "new"` and a full SKILL.md (frontmatter `name` + `description`, then the body). The description says what it does and when to use it, in under ~200 characters.
- **RETIRE:** you can't delete skills; tell the user which skill to remove from their skills list and why.
- Batch up to three proposals per call; make more calls if needed.

Only the user's own skills can be improved. For a built-in or plugin skill, propose a new skill under a different name with a description saying when to use it instead.

## Step 4: Verify

Before finishing, check each proposal:
- Re-read the changed section: does it read correctly from top to bottom?
- Would the user's exact wording from Step 1 now trigger the right skill?
- Does every TUNE fix the root cause in the table, not just the symptom?
- Is the SKILL.md body still under ~500 lines?

## Step 5: Report

Keep it short:
- Mistake score and the Step 1 table (or "no corrections this session")
- The change plan
- Which proposals are in the cards above, and anything the user needs to do (save, delete a retired skill)

## Anti-patterns

| Anti-pattern | Why it fails | Instead |
|---|---|---|
| Skipping the trace | Same mistakes repeat | Always do Step 1 |
| Vague fixes ("be more careful") | Nothing changes next time | Concrete instruction at the point of failure |
| Appending notes to the bottom | Never read | Rewrite the section in place |
| New skill for a single instance | Clutter, overlapping triggers | Grow an existing skill |
| Auditing only skills that ran | Misses skills that should have triggered | Check Q6 for every row in Step 1 |