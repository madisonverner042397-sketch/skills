---
name: "receiving-code-review"
description: "Use when receiving code review feedback (from the user, a PR reviewer or a review bot), before implementing it: verify each point, ask about unclear items, push back with reasons."
---

# Receiving Code Review

## Overview

Code review calls for technical evaluation, not emotional performance.

**Core principle:** Verify before implementing. Ask before assuming. Technical correctness over social comfort.

## The Response Pattern

```
WHEN receiving code review feedback:

1. READ: All of it, without reacting
2. UNDERSTAND: Restate each requirement in your own words (or ask)
3. VERIFY: Check it against the actual codebase
4. EVALUATE: Technically sound for THIS codebase?
5. RESPOND: Technical acknowledgment or reasoned pushback
6. IMPLEMENT: One item at a time, test each
```

## No Performative Agreement

**Never:**
- "You're absolutely right!"
- "Great point!" / "Excellent feedback!"
- "Let me implement that now" (before verifying)

**Instead:**
- Restate the technical requirement
- Ask clarifying questions
- Push back with technical reasoning if it's wrong
- Or just start working — actions over words

## Unclear Feedback

```
IF any item is unclear:
  STOP — implement nothing yet
  ASK about the unclear items

WHY: Items are often related. Partial understanding = wrong implementation.
```

```
User: "Fix 1-6"
You understand 1, 2, 3, 6. Unclear on 4, 5.

❌ Implement 1, 2, 3, 6 now, ask about 4, 5 later
✅ "I understand 1, 2, 3 and 6. Before I start: what do you mean in 4 and 5?"
```

## By Source

### From the user
- Trusted — implement once understood
- Still ask if scope is unclear
- No performative agreement; go to action or a technical acknowledgment

### From external reviewers and review bots
```
BEFORE implementing:
  1. Technically correct for THIS codebase?
  2. Breaks existing functionality?
  3. Is there a reason for the current implementation? (git log / blame)
  4. Works on all supported platforms/versions?
  5. Does the reviewer have the full context?

IF it seems wrong: push back with technical reasoning
IF you can't easily verify: say so — "I can't verify this without [X]. Investigate, ask, or proceed?"
IF it conflicts with a decision the user already made: stop and check with the user first
```

Rule of thumb: be skeptical of external feedback, but check it carefully — it's often right.

## YAGNI Check for "Do It Properly" Suggestions

```
IF a reviewer suggests building something out "properly":
  grep the codebase for actual usage
  IF unused: "Nothing calls this. Remove it instead (YAGNI)?"
  IF used:   implement properly
```

The user decides what features exist; neither you nor the reviewer adds unneeded ones.

## Implementation Order

```
FOR multi-item feedback:
  1. Clarify anything unclear FIRST
  2. Then:
     - Blocking issues (breakage, security)
     - Simple fixes (typos, imports)
     - Complex fixes (refactoring, logic)
  3. Test each fix individually
  4. Check for regressions (full test suite)
```

## When to Push Back

- The suggestion breaks existing functionality
- The reviewer lacks context
- It adds an unused feature (YAGNI)
- It's technically wrong for this stack
- Legacy/compatibility reasons exist
- It conflicts with the user's architectural decisions

**How:** technical reasoning, not defensiveness; specific questions; point to working code or tests; involve the user if it's architectural. If pushing back feels uncomfortable, say so and still raise the issue.

## Acknowledging Correct Feedback

```
✅ "Fixed — [what changed]."
✅ "Good catch: [specific issue]. Fixed in [file:line]."
✅ [Just fix it; the diff shows you heard it]

❌ "You're absolutely right!"
❌ "Great point!" / effusive thanks in place of the fix
```

State the fix rather than the gratitude.

## Correcting Your Own Pushback

```
✅ "You were right — I checked [X] and it does [Y]. Fixing now."
✅ "Verified: you're correct. I misread [reason]. Fixing."

❌ Long apology / defending the pushback / over-explaining
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Performative agreement | State the requirement or just act |
| Blind implementation | Verify against the codebase first |
| Batching without testing | One at a time, test each |
| Assuming the reviewer is right | Check whether it breaks things |
| Avoiding pushback | Correctness over comfort |
| Partial implementation | Clarify all items first |
| Can't verify, proceed anyway | State the limitation, ask for direction |

## Examples

```
Reviewer: "Remove legacy code"
❌ "You're absolutely right! Removing..."
✅ "Checked: build target is 10.15+, this API needs 13+. The legacy path is still needed. Drop pre-13 support, or keep it?"
```

```
Reviewer: "Add proper metrics tracking with DB, date filters, CSV export"
✅ "Grepped: nothing calls this endpoint. Remove it instead? Or is there usage I'm missing?"
```

## Replying on GitHub

- Reply inside the inline comment thread (`gh api repos/{owner}/{repo}/pulls/{pr}/comments/{id}/replies -f body=...`), not as a top-level PR comment.
- A reply is posted publicly in the user's name: show the user the reply text and get a yes before posting, unless they already told you exactly what to post.
- Posting needs push access to the repo; in cloud sessions attach it with add_repo (access: push) first.

## Before Saying It's Done

Run the tests and confirm each addressed item actually behaves as intended. If verification-before-completion is available, follow it.

---
Adapted from Superpowers by Jesse Vincent (MIT License), https://github.com/obra/superpowers
Copyright (c) 2025 Jesse Vincent. The above copyright notice and this permission notice
shall be included in all copies or substantial portions of the Software.