---
name: "blind-red-team"
description: "Use when a group or a single reasoner reached consensus quickly, a plan everyone likes needs review, agreement is unanimous, or a design's security or robustness must be tested."
---

# Red Team / Ipcha Mistabra

## Overview

Consensus magnifies blind spots. Janis's groupthink studies (*Victims of Groupthink*, 1972) showed that close-knit groups suppress dissent exactly when the stakes are highest. The fix is not "be more open-minded"; it's **structural**: give someone the *job* of attacking the position. Origins: the Vatican's devil's advocate (formalized under Sixtus V, 1587), military red teams, and, after the 1973 Yom Kippur intelligence failure, Israeli military intelligence's standing devil's-advocate office "**Ipcha Mistabra**" (Aramaic: "the opposite is probable"). Its mandate is to challenge the consensus assessment, because unanimity is itself a sign that something got filtered out. (The pop-culture "tenth man rule", where nine agree and the tenth must dissent, is the fictional version from *World War Z*, 2013. The real mechanism is the standing office.)

**Dissent must be a role, not a personality trait. Roles survive social pressure; volunteers don't.**

## When to Use

- A decision was reached fast with no serious objections
- A plan everyone benefits from believing will work
- Security, reliability or adversarial surfaces (the attacker IS a red team; get there first)
- Solo work: you've reviewed your own output and found it good

## The Procedure

1. **Commission the attack explicitly**: "Your job is to make the strongest case that this fails, is wrong or gets breached." Success for the red team means finding holes, so finding holes is now loyal behavior.
2. **Give the red team the real thing**: the actual code, plan or data. Attacking a summary produces summary-grade findings.
3. **Attack the claims everything rests on, not the edges.** Make the red team name the plan's 2-3 critical assumptions and go after those.
4. **The defenders answer findings with evidence, not reassurance.** "We considered that" means showing where.
5. **Record attacks that remain unresolved** as explicit accepted risks, each with an owner.

## Solo / Agent Variant

Start a genuinely separate pass (a subagent, a second model, or a fresh session without your reasoning in context) prompted ONLY to refute. Never ask it to "review this" (reviews drift toward approval); always ask it to "find the strongest case this is wrong." A red team that shares your full context inherits the conclusions you jumped to and the evidence you filtered.

## Common Mistakes

- Rotating devil's advocacy as a token ritual, where the advocate raises mild objections everyone rebuts. Nemeth, Brown & Rogers (2001, *EJSP*): *authentic* dissent stimulates better thinking; performed dissent doesn't. The advocate needs real license and real stakes.
- Red-teaming once, patching, and never attacking the patch.
- Letting the plan's author play their own red team with full context. That tests memory, not the plan.
- Treating unanimous agreement as strength. For Ipcha Mistabra, it's the trigger.