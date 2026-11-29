---
name: "executing-plans"
description: "Use when carrying out a written implementation plan yourself in the current session, task by task, as the implementer rather than handing tasks to subagents."
---

# Executing Plans

Adapted from obra/superpowers (MIT). The original drives helper scripts; this version does the same steps by hand.

Carry out the plan one task at a time in this session, then get one fresh-eyes review of the whole result at the end. If the tasks are independent and you can dispatch subagents, subagent-driven-development may suit better.

## Setup

1. Work somewhere isolated: a separate branch or worktree for code (see using-git-worktrees).
2. Create a ledger file that git ignores, for example `.plan-work/<plan-name>/progress.md`. It records each finished task, each ruling and each deferred item, so the work survives context resets.
3. Load test-driven-development before Task 1.
4. Read the whole plan once and look for conflicts between tasks. Record a ruling for each one in the ledger before starting.

## Each task

1. Note the starting commit.
2. Follow the steps in order, test first: write the test, watch it fail, make it pass.
3. Where the plan gives an `Expected:` output, compare the real output with it. A mismatch is a finding, not a detail.
4. Code wrong: use systematic-debugging. Plan wrong: make a ruling, write it in the ledger with the reason, and carry on.
5. Mark the task done in the ledger only after its tests pass, and paste the test output as evidence.

## Final review

Review the whole change against the plan, ideally with a fresh subagent that hasn't seen your reasoning (see blind-red-team). Fix only Critical and Important findings, each with a test that failed before the fix and passes after. Log Minor findings in the ledger as deferred.

## Finish

Report every ruling and deferred item to the user, delete the plan's work folder, and use finishing-a-development-branch.

## Stop and ask only for

- Irreversible or destructive operations
- Security-sensitive actions
- Side effects outside the work area: merges, pushes to shared branches, publishing
- A plan so broken that every path forward is a guess

Everything else: decide, record it in the ledger, continue.