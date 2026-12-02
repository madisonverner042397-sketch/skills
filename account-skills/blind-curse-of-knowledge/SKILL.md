---
name: "blind-curse-of-knowledge"
description: "Use when writing docs, error messages, onboarding, tutorials, API designs, UX copy, or teaching, or when something you built seems self-explanatory."
---

# Curse of Knowledge

## Overview

Camerer, Loewenstein & Weber (1989, *JPE*): once you know something, you **cannot accurately imagine the mind of someone who doesn't**. Better-informed traders couldn't ignore their extra information even when their profit depended on it. Elizabeth Newton (1990): people tapping out songs predicted listeners would name the tune about 50% of the time; the actual rate was **2.5%**. The tapper hears the melody in their head; the listener hears knocking.

**Your design, docs and API are the taps. You hear the melody. The user hears knocking, and you can't hear the knocking anymore.**

## When to Use

- Writing documentation, READMEs, error messages, commit messages, tutorials
- Designing APIs, CLIs, onboarding flows, empty states
- "It's self-explanatory" / "users will figure it out" / "the name makes it obvious"
- An expert reviewing material meant for beginners (the worst pairing)
- (Agents) Explaining your own work to the user in your own internal terms

## The Procedure

1. **List the invisible prerequisites**: what must a reader already know for this to make sense (vocabulary, mental model, context, earlier steps)? The items you almost didn't list are the curse; to you they've become reality, not knowledge.
2. **Rebuild from the reader's actual state**, not yours minus a bit: what do they see FIRST, what will they try FIRST, what does this error message mean if you don't know the internals?
3. **Test on a real non-knower**, the only reliable cure. A newcomer trying the task cold beats ten expert reviews; it shows you what you can't see about your own work. With no human available, a fresh model session with zero context is a cheap stand-in.
4. **Write to the failure point**: wherever the non-knower stalled is where the melody was silently playing in your head. Fix that spot and test again.

## Quick Reference

| Curse tell | Fix |
|---|---|
| "Obviously / simply / just" in docs | Each one hides a prerequisite: unpack it or delete it |
| Error message names internal state | Rewrite it from the user's visible world, plus the next action |
| Doc explains what it does, not when or why you'd want it | You know the context and the reader doesn't: add it |
| "No one asked questions" | Silence isn't clarity; confused users often just leave |

## Common Mistakes

- Imagining a beginner by dumbing down your own view. You can't unknow; get an actual outsider (the whole finding is that imagining fails).
- Testing on colleagues who share your context. They hear the same melody.
- Adding MORE text as the fix. The curse usually hides missing *framing*, not missing detail. One sentence of "what this is and when you need it" beats three paragraphs of how.