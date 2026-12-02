---
name: "think-parallel-perspectives-review"
description: "Review a decision or idea through separated lenses one at a time (facts, upside, risks, intuition, alternatives, process) so no mode dominates, then synthesize the central tension."
---

<!-- Adapted from thinking-framework-skills, github.com/product-on-purpose/thinking-framework-skills, Apache-2.0 -->

# Parallel Perspectives Review

In ordinary review one mode dominates: the cautious voice or the optimist colors everything. This skill looks at the same decision through one lens at a time, then synthesizes. It's the generic mechanism behind Six Thinking Hats, used descriptively, without relying on the brand's marketing claims.

Difference from `perspective-council`: that skill runs different *reasoning methods* and makes them rebut each other. This one separates *modes of attention* (facts, feelings, risks) on one decision. Use this for a rounded first look; use the council for a hard contested question.

## When to use
- A decision needs a balanced look before committing.
- Risk-aversion or optimism is dominating.
- Intuition and alternatives keep getting skipped.

## When not to use
- One lens obviously decides it.
- Adversarial stress-testing of one thesis (use `blind-red-team`) or failure causes (pre-mortem in `hypotheticals-counterfactuals`).

## Steps
1. **State the decision** in one sentence. If the user is personally involved, optionally restate it in the third person first (a distancing move studied for personal problems).
2. **One lens at a time,** writing only what that lens surfaces:
   - **Facts:** what's known, what's missing
   - **Upside:** value and best case
   - **Risks:** cautions and downside
   - **Intuition:** gut read, named as such
   - **Alternatives:** other options, creative angles
   - **Process:** big picture and next step
3. **Keep lenses clean.** If subagents are available, run each lens in its own subagent given only the step 1 statement. Drop a lens that doesn't apply and say so.
4. **Synthesize:** a balanced read that names the central tension to resolve.

## Output
```markdown
# Multi-lens review: <decision>
| Lens | What it surfaces |
|---|---|
| Facts | |
| Upside | |
| Risks | |
| Intuition | |
| Alternatives | |
| Process | |
## Synthesis
Central tension: ... · Leaning: ... · What would change it: ...
```

## Evidence and limits
Separating modes is modestly supported; a review of thinking-skills frameworks (Moseley et al., 2005) found the branded framework's evidence sparse, and the often-quoted "493%" productivity claim is uncited and not used. The third-person pre-pass is supported only for people reflecting on their own problems (Grossmann and Kross 2014). Not validated on AI agents.