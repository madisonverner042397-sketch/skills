---
name: "diverse-reasoning-debate"
description: "Use for hard, high-stakes decisions or problems with competing valid answers: run a debate where each voice uses a different reasoning method, then synthesize a verdict."
---

# Diverse Reasoning Debate

One mind tends to reason one way. This skill makes you attack a problem with genuinely different **reasoning methods**, let them argue, and only then decide.

## When to use — and when not

**Use for:** architecture or strategy decisions, ambiguous trade-offs, a plan you're about to commit to, a problem where your first answer came too easily.

**Skip for:** factual lookups (search instead), simple tasks, anything with one checkable right answer (just verify it). Debate costs several times the tokens of a single answer; spend it where being wrong is expensive.

**Personas are not the point.** Labelling a voice "senior architect" doesn't make it smarter. What matters is that each voice *reasons differently*. Names are just handles.

## The voices (pick 3–5 that fit)

| Voice | Reasoning method | Core question |
|-------|-----------------|---------------|
| First-principles | Strip to fundamentals and rebuild | What must be true, ignoring how it's usually done? |
| Empiricist | Evidence and base rates | What do data, past cases, and similar projects show? |
| Pre-mortem | Work backward from failure | It's a year later and this failed — why? |
| Steelman opponent | Strongest case for the rejected option | What's the best argument against my current lean? |
| Constraints | Resources, time, skills, reversibility | What can actually be done with what we have? |
| User / stakeholder | Outside-in impact | Who is affected and what would they say? |
| Second-order | Downstream consequences | And then what? What does this make easier or harder later? |
| Inversion | Avoid stupidity rather than seek brilliance | What would guarantee a bad outcome? Are we doing any of it? |

Always include **Pre-mortem** or **Steelman opponent** — at least one voice must argue against your current lean.

## Process

### 1. Frame (before any voice speaks)
- The decision or question, in one sentence
- The options on the table (add one the user didn't name, if a real one exists)
- What "good" means: the criteria, ranked
- Your current lean, stated honestly — so the voices can attack it

### 2. Independent round
Each voice answers **separately**, without seeing the others: position, 2–3 reasons, evidence (cite sources or say "assumption"), confidence 1–5, and its own blind spot. Keep each to a short paragraph.

If a subagent tool is available and the user wants it, run voices as separate agents for real independence; otherwise write each in sequence and don't revise earlier ones.

### 3. Clash round
- List where voices **disagree**, and the crux of each disagreement (the fact or value it hinges on)
- Each voice gets one rebuttal to the strongest opposing point
- Mark any crux that a quick check could settle — then check it (search, run code, read the file) instead of arguing

### 4. Synthesize
```
## Verdict
[Recommended option, one sentence]

## Why
[2-4 reasons, naming which voices carried them]

## What would change my mind
[The crux facts; if X turned out true, choose Y instead]

## Risks and mitigations
[From the pre-mortem / second-order voices]

## Dissent
[The strongest surviving objection, stated fairly]

## Next step
[One concrete action, ideally a cheap test of the riskiest assumption]
```

## Rules

- Voices must actually disagree when the evidence allows it. If all agree in round 2, run the Steelman opponent again harder before concluding.
- No straw men: each voice argues as well as a real expert holding that view would.
- Evidence beats eloquence: a sourced point outweighs a confident one.
- The verdict can be "not enough information" — then the next step is the cheapest way to get it.
- For the user's own decisions (career, money, relationships), present the synthesis and leave the choice with them.

## Red flags

- Voices that sound different but reason the same way
- A verdict identical to your starting lean with no real challenge survived
- Debating a question one search or test would settle
- Running the full process on a trivial question