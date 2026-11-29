---
name: "blind-falsification"
description: "Use when testing a hypothesis, debugging, validating a fix, designing experiments or test suites, or when checks keep passing."
---

# Falsification

## Overview

Karl Popper (*Logik der Forschung*, 1934): a claim earns credibility only by surviving attempts to **refute** it; confirming cases are cheap and endless. Wason's 2-4-6 experiment (1960) showed the default human strategy: asked to discover a rule, people propose only sequences their hypothesis says are valid, get "yes" after "yes", and confidently announce the wrong rule. They never propose a sequence their hypothesis says should FAIL.

**The blind spot: a green test you designed to pass tells you almost nothing. The information is in the test designed to fail.**

## When to Use

- Verifying a bug fix ("it works now")
- Any hypothesis about system behavior, user behavior or root cause
- Writing tests for new code
- A validation process that has never rejected anything

## The Procedure

1. **State the claim so it CAN fail**: "the fix works" becomes "with input X the output is Y, and under the old conditions Z it would have errored." Rewrite or discard claims that can't fail ("should be more robust").
2. **Design the killer test first**: what observation would prove the claim *wrong*? Run that, not only the demo of it working. For a bug fix: reproduce the original failure, confirm it's gone, AND confirm the test fails again when the fix is reverted.
3. **Probe the boundary (the 2-4-6 lesson)**: try cases your hypothesis says should FAIL: negative cases, edge inputs, the neighboring case that shouldn't work. If everything you try passes, you're only sampling inside your hypothesis.
4. **Count survival, not confirmations**: one serious refutation attempt survived is worth more than 10 confirming runs. Track which you have.

## Quick Reference

| Situation | Falsification move |
|---|---|
| "Fix verified, it works now" | Revert the fix, the test must fail, then restore it |
| Hypothesis about the root cause | Predict something it rules out; check that |
| All tests green | Add the test that SHOULD fail (wrong input, boundary) |
| "Can't reproduce" | Define what observation would count as reproduced |

## Common Mistakes

- Running the happy path 5 times and calling it verification. That's Wason's trap with extra steps.
- Writing tests after the code that assert whatever the code currently does (confirmation built into CI).
- Protecting a hypothesis with a new excuse each time it's contradicted ("it only fails when..."), which Popper saw as the mark of pseudoscience. Two patches means the hypothesis is dead.
- Demanding falsification only of claims you dislike (see blind-consider-the-opposite).