---
name: "blind-dunning-kruger"
description: "Use in an unfamiliar domain, when something looks right but hasn't been verified, when confidence is high without outside checks, or when judging your own competence at a task."
---

# Dunning-Kruger: The Double Curse

## Overview

Kruger & Dunning (1999, *JPSP*): poor performers overestimate themselves not because they're arrogant, but because **the skills needed to produce a right answer are the same skills needed to recognize one**. Incompetence carries a double curse: you fail AND you can't detect the failure. A corollary that's often missed: top performers *under*estimate their relative standing, because they assume tasks that are easy for them are easy for everyone (false consensus).

**In an unfamiliar domain, your error detector is broken in exactly the places your generator is.**

## When to Use

- Working outside your (or the codebase's) established competence: a new language, framework, domain or API
- Output "looks right" and you're about to ship on that signal
- Estimating your own accuracy: "I'm confident this is correct"
- Reviewing an expert's work in their domain, or a novice's confident claim

## The Procedure

1. **Rate your familiarity with the domain honestly**: worked in it repeatedly, adjacent, or new. New or adjacent means treating your internal confidence as noise.
2. **Swap internal checks for outside ones**: run the code, read the actual docs, execute the test, look up the current API. The "looks right" signal is only reliable where competence already exists.
3. **Assume specific errors you can't see**: in a new domain, list the standard beginner traps (ask "what do novices in X always get wrong?") and check each one explicitly.
4. **Invert it for expertise**: where you ARE strong, don't assume the reader or user shares it. Spell out what feels obvious (see blind-curse-of-knowledge).

## Quick Reference

| Signal | Meaning |
|---|---|
| High confidence + unfamiliar domain | Double-curse zone: verify from outside |
| High confidence + familiar domain | Usable, but still spot-check |
| "This was easy" in your specialty | Others likely find it hard: document more |
| Can't say how you'd detect an error | You can't detect it: get an outside check |

## Common Mistakes

- Making up for it with humility theater ("I might be wrong") while still shipping unverified work. The fix is verification, not hedging.
- Believing that knowing about Dunning-Kruger exempts you from it (that's the bias blind spot; see blind-bias-blind-spot).
- Applying it only to others. The finding is about whoever is doing the judging, which right now is you.
- Overstating the finding. How big the effect is remains debated, and some researchers argue part of the classic pattern is a statistical artifact (regression to the mean). The procedure doesn't depend on the size of the effect: in unfamiliar domains, verify from outside either way.