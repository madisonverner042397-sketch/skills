---
name: "think-contradiction-resolution"
description: "Turn a stuck trade-off into a TRIZ-style contradiction to dissolve: state the ideal result, try separation in time, space, scale or condition, and resolve it or honestly flag a real trade-off."
---

<!-- Adapted from thinking-framework-skills, github.com/product-on-purpose/thinking-framework-skills, Apache-2.0 -->

# Contradiction Resolution

Most problems arrive as trade-offs: cheaper but flimsier, faster but riskier. The reflex is to find the least-bad point on the curve. This skill first tries to **dissolve** the trade-off so you stop trading A against B, and settles for a compromise only after a disciplined attempt fails. It's the de-branded core of TRIZ (Genrich Altshuller, from 1946).

## When to use
- A problem has collapsed into "A vs B" and nobody has tested whether the trade-off is necessary.
- The same painful balance keeps recurring (thorough vs fast, secure vs convenient).
- The opposing needs might hold at different times, places, scales or conditions.

## When not to use
- The trade-off is fundamental (physical law, money spent vs kept, hard regulation). Say so and decide under it.
- You need many ideas: use `brainstorming`.
- It's a polarity to manage over time (centralize vs decentralize), not eliminate.
- There's no real opposition, just a vague problem; frame it first.

## Steps
1. **Name the pair:** "to get more of A, we must accept less of B." Classify: **technical** (improving A degrades a different parameter B) or **physical** (one parameter must have two opposite values).
2. **Ideal Final Result:** the benefit delivered with no new cost, harm or mechanism, ideally "it happens by itself". Strip every "how".
3. **Try to dissolve it:**
   - Physical: separate in **time** (each holds at a different moment), **space** (different place or part), **scale** (move a requirement to the larger system or a sub-part), **condition** (different case, segment or trigger).
   - Technical: prompt with inventive principles: segmentation, asymmetry, nesting, prior action, "the other way round", dynamics, intermediary. Treat any contradiction matrix as an idea prompt, not a lookup.
4. **Resolve or exit honestly:** state the concrete change, or declare a genuine trade-off and decide under it. Never dress a compromise up as a dissolution.

## Output
```markdown
# Contradiction worksheet: <problem>
Pair: more A (...) costs B (...) · Type: technical / physical
Ideal Final Result: ...
| Attempt | Operator | Idea | Dissolves it? |
|---|---|---|---|
| 1 | Separation in time | | yes / no / partly |
Outcome: resolution = ... OR genuine trade-off -> decide using ...
```

## Evidence and limits
Quasi-experimental studies suggest TRIZ-style methods raise novelty and variety of ideas while lowering quantity; the classic contradiction matrix covers only about 10-15% of problems in one analysis (Spreafico and Russo 2018); one AI-context study (Ge et al. 2025, n=32) had mixed results. Claim: tests whether a trade-off is real and often dissolves it, not a measured outcome gain.