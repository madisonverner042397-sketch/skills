---
name: "blind-chestertons-fence"
description: "Use before deleting code, removing a check, simplifying a process, dropping a config flag, or removing anything that \"serves no purpose\", especially in unfamiliar or legacy systems."
---

# Chesterton's Fence

## Overview

G.K. Chesterton (*The Thing*, 1929, "The Drift from Domesticity"): a reformer finds a fence across a road and says "I don't see the use of this; let us clear it away." The intelligent reformer answers: "**If you don't see the use of it, I certainly won't let you clear it away. Go away and think. Then, when you can come back and tell me that you do see the use of it, I may allow you to destroy it.**"

The blind spot is uneven visibility: a thing's *cost* is visible now, but its *purpose* may only show up under conditions you haven't seen (the leap-year bug, the one enterprise client, the race that happens under load). "I can't see a reason" is a statement about what you can see, not about whether there's a reason.

## When to Use

- Deleting "dead" code, "redundant" checks, "pointless" retries, "legacy" branches
- Simplifying a process or workflow you didn't design
- Removing config flags, feature gates, timeouts, sleeps, locks, defensive copies
- Onboarding into a codebase and itching to clean up
- (Agents) Dropping a rule, limit or stored lesson that seems to get in the way

## The Procedure

1. **Assume competence**: someone paid a cost to build this. Start from "this solved a problem"; the burden of proof is on removal.
2. **Dig up the origin**: run `git log -p --follow` on the lines, and read the commit message, linked issue and PR discussion. Search the tracker for the filename. Ask the author if you can reach them.
3. **Reconstruct the trigger**: what input, load, date or client would exercise this? If you can name it, test whether it can still happen.
4. **Then decide with evidence**:
   - Reason found and still applies: keep it, and document it inline so the next person doesn't repeat this.
   - Reason found and obsolete: remove it, citing the evidence in the commit.
   - No reason found after a real search: removable, but behind the cheapest safety net (a flag, a revertable commit, a canary). Absence of evidence was your judgment call.

## Quick Reference

| Tell | Move |
|---|---|
| "This does nothing" | `git log --follow` before deleting |
| "Weird workaround, probably cargo cult" | Find the bug it worked around; check whether it's fixed upstream |
| Magic sleep, retry or limit | Reconstruct the failure it absorbs |
| "Nobody knows why this exists" | That's a documentation task AND a removal blocker |

## Common Mistakes

- Treating the principle as "never remove anything". Chesterton's point is *order*: understand first, then remove freely. Fence-worship is the opposite failure.
- Searching for 30 seconds, finding nothing, and going ahead as if cleared. The search should match how much could break.
- Removing five fences in one commit. When something breaks, you can't tell which fence held the goat.