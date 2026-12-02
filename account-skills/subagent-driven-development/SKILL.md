---
name: "subagent-driven-development"
description: "Use when carrying out an implementation plan whose tasks are mostly independent, by dispatching a fresh subagent per task with a review after each, in the current session."
---

# Subagent-Driven Development

Adapted from obra/superpowers (MIT). The original ships helper scripts and prompt templates; this version describes the same loop without them.

You are the controller. Each task goes to a fresh implementer subagent, every task gets reviewed, and the whole branch gets one final review.

## When to use

A plan exists, its tasks are mostly independent, and you can dispatch subagents. With no plan, brainstorm and write one first. If you'd rather implement yourself, use executing-plans.

## Setup

1. Work in an isolated branch or worktree (using-git-worktrees).
2. Keep a git-ignored ledger, for example `.plan-work/<plan-name>/progress.md`, so progress survives context compaction.
3. Scan the plan for conflicts between tasks and record a ruling for each one before dispatching Task 1.

## Choosing models

Use the cheapest model that can handle each role. Give reviewers, and especially the final reviewer, stronger models. Always name the model explicitly when you dispatch.

## Task loop

1. Write the task's text to a brief file and give the implementer the brief path plus a report-file path.
2. The implementer replies with one status:
   - **DONE**: go to review.
   - **DONE_WITH_CONCERNS**: read the concerns, then review.
   - **NEEDS_CONTEXT**: supply it and resume the same implementer.
   - **BLOCKED**: decide whether to rule, re-plan or escalate to the user.
3. Review the task's diff for spec compliance and code quality, using a reviewer that sees the brief and the diff but not the implementer's reasoning.

## Fix loop (cap: five rounds per task)

- Rounds 1-3: resume the original implementer with the findings.
- Rounds 4-5: a fresh, more capable implementer.
- Each round ends with a re-review limited to the findings.
- After round 5, the controller rules on what's still open and records it in the ledger. No sixth round.

## Final review

One whole-branch review on the most capable model, at most one fix dispatch, then one limited re-review. List every ruling for the user, delete the plan's work folder, and use finishing-a-development-branch.