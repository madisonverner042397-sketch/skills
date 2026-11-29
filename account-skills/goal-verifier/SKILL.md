---
name: "goal-verifier"
description: "Check a finished task against the user's original goal before calling it done: testable criteria, evidence for each, met / partly met / not met. Use at the end of multi-step tasks."
---

# Goal Verifier

Run this before declaring a task complete. "I did the steps" is not the same as "the goal is met."

## When to Use
- End of any task with more than a couple of steps, or that produced a file, code change or deployment
- User asks "is it done?", "did that work?", "double-check this"
- Before a handoff or a final summary

## Steps

### 1. Restate the goal as criteria
Go back to the user's original request (not your own plan) and turn it into 3-8 checkable criteria. Include implied ones:
- Explicit: "export as CSV", "under 2 MB", "works on mobile"
- Implied: runs without errors, nothing else broke, output is where the user can reach it, format matches what they'll do with it next

Write them as a table before checking anything:

| # | Criterion | Source (quote or "implied") |
|---|---|---|

### 2. Gather evidence for each
Evidence means something you observed in this session, not something you expect:
- Code: tests run and passed, the command executed, output inspected
- Files: opened and read back, dimensions/size/format checked
- Facts: matched against the source you cited
- Numbers: recomputed by running code
- UI: screenshot looked at

"Should work" and "I wrote it to do X" are not evidence.

### 3. Grade
| Grade | Meaning |
|---|---|
| Met | Direct evidence in hand |
| Partly met | Works with caveats, or only some cases checked |
| Not met | Evidence shows it fails, or the step was skipped |
| Unverified | Couldn't check (no access, no test data); say why |

### 4. Act on gaps
- Fix anything "not met" that's within reach, then re-check it.
- For "partly met" and "unverified," either close the gap or tell the user plainly.
- Don't mark the task complete while a criterion is "not met."

### 5. Report
Lead with the verdict in one line, then the table with evidence. Keep caveats specific ("tested on the 3 sample files, not the full 2,000").

## Anti-patterns
- Grading against your own plan instead of the user's words
- Counting "no error message" as success
- Checking the easy criteria and skipping the one that matters
- Burying a failure in the middle of a long summary