---
name: "requesting-code-review"
description: "Use after finishing a feature, a tricky bug fix, or before merging or opening a PR: review the diff against the requirements with fresh eyes and get a ranked list of issues and a merge verdict."
---

# Requesting Code Review

Catch issues before they cascade into more work. The reviewer judges the **work product** against the **requirements** — never your session's reasoning.

**Core principle:** Review early, review often.

## When

**Always:** after a major feature; before merging or opening a PR.
**Worth it:** when stuck (fresh perspective), before a refactor (baseline), after a complex bug fix.

## 1. Pin the range

```bash
BASE_SHA=$(git merge-base origin/main HEAD)   # or the commit before your work
HEAD_SHA=$(git rev-parse HEAD)
git diff --stat $BASE_SHA..$HEAD_SHA
```

Shallow clone (`fatal: bad revision`)? Fetch enough history first: `git fetch --depth=200 origin main`.
Uncommitted work? Commit it first, or review `git diff HEAD` instead and say so.

## 2. Choose who reviews

- **Independent reviewer (preferred for big or risky changes):** if the user wants it and a subagent tool is available, dispatch a general-purpose agent with the prompt below. It starts cold, so it can't grade its own reasoning.
- **Self-review in a separate pass:** otherwise, do it yourself as a distinct step — re-read the requirements, then read the diff top to bottom as if someone else wrote it, using the same checklist and output format. Say in your report that it was a self-review.

## 3. Reviewer prompt (fill the brackets)

```
You are a senior code reviewer. Review completed work against its requirements and find issues before they cascade.

## What was implemented
[DESCRIPTION]

## Requirements / plan
[REQUIREMENTS — task text, issue, or plan file path]

## Range
Base: [BASE_SHA]  Head: [HEAD_SHA]
  git diff --stat [BASE_SHA]..[HEAD_SHA]
  git diff [BASE_SHA]..[HEAD_SHA]

## Rules
- Read-only: don't change the working tree, index, HEAD or branches. Use git show/diff/log. For another revision, use a temp worktree (git worktree add /tmp/review-[SHA] [SHA]).
- Do the whole review yourself; don't spawn other agents. If the diff is large, review in passes and say so.
- The spec is a vision, not an exhaustive list. Where it's silent, a reasonable user's expectation is a requirement.
- Before the verdict, list anything you considered and set aside as out of scope, one line each with the reason.

## Check
Plan alignment: matches requirements? deviations justified? anything missing?
Code quality: separation of concerns, error handling, types, DRY without premature abstraction, edge cases.
Architecture: sound design, performance, security, fits surrounding code.
Tests: real behaviour (not just mocks), edge cases, integration where it matters, all passing.
Production: migrations, backward compatibility, docs, obvious bugs.

## Output
### Strengths  (specific)
### Issues
#### Critical (must fix) — bugs, security, data loss, broken functionality
#### Important (should fix) — architecture, missing features, error handling, test gaps
#### Minor (nice to have) — style, small optimizations, docs
For each: file:line, what's wrong, why it matters, how to fix if not obvious.
### Set aside  (one line each, with reason)
### Assessment
Ready to merge? Yes | No | With fixes
Reasoning: 1-2 sentences.

Do: rate by real severity, be specific, explain why, give a clear verdict.
Don't: say "looks good" without reading, mark nitpicks Critical, comment on code you didn't read, be vague.
```

## 4. Act on the findings

- **Critical:** fix now.
- **Important:** fix before moving on or merging.
- **Minor:** note for later (or fix if trivial).
- **Reviewer wrong?** Push back with reasoning and point to code or tests that prove it. If receiving-code-review is available, follow it.
- Re-run tests after fixes; if verification-before-completion is available, follow it before calling the work done.

## Red Flags

- Skipping review because "it's simple"
- Ignoring Critical issues, or proceeding with unfixed Important ones
- Handing the reviewer your session history instead of the requirements and diff
- Arguing with valid technical feedback

---
Adapted from Superpowers by Jesse Vincent (MIT License), https://github.com/obra/superpowers
Copyright (c) 2025 Jesse Vincent. The above copyright notice and this permission notice
shall be included in all copies or substantial portions of the Software.