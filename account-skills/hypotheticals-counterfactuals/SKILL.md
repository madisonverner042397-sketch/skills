---
name: "hypotheticals-counterfactuals"
description: "Structured 'what if' thinking: counterfactuals on past decisions, 2-4 future scenarios, pre-mortems, assumption reversal and stress tests, ending in concrete actions and signposts to watch."
---

# Hypotheticals and Counterfactuals

| Type | Direction | Question | Purpose |
|---|---|---|---|
| Counterfactual | Past | "What would have happened if...?" | Understand causes, learn from decisions |
| Hypothetical | Future | "What could happen if...?" | Prepare for uncertainty, test decisions |

## Steps
1. **Focal question:** a past decision, a future possibility, or an assumption to test. Set the time horizon.
2. **Generate:** counterfactual = change one key factor; hypothetical = 2-4 plausible, qualitatively different futures.
3. **Develop each:** what's different, the causal mechanism (how, not just what), key assumptions.
4. **Implications:** what each teaches, which assumptions it tests, which risks it reveals.
5. **Actions:** prepare, hedge, pivot, or double down.
6. **Signposts:** observable signals of which scenario is unfolding; review dates.

## Patterns
- **Pre-mortem:** "It's <date>; the project failed completely. Why?" List causes specific to this context, rank the top 3-5, mitigate now with owners.
- **Counterfactual causal analysis:** "If we had done X instead of Y..." Trace the different outcome to find what actually mattered.
- **Three scenarios:** optimistic / baseline / pessimistic, each with a rough probability.
- **2x2 matrix:** two key uncertainties make four named worlds.
- **Assumption reversal:** "What if our key assumption is backwards?" (our advantage is a liability; the real problem is different; the customer is wrong).
- **Stress test:** push key variables to extremes; does the decision still hold?

## Guardrails
1. **Plausible, not just imaginable.**
2. **Minimal rewrite:** change one thing in a counterfactual, so the cause is isolated.
3. **Mechanism required:** "sales higher because lower price -> higher conversion", not "sales higher".
4. **Rough probabilities** so scenarios aren't treated as equally likely.
5. **Concrete time horizon** ("in 6 months, under 1,000 users").
6. **2-4 scenarios,** qualitatively different, not 10% / 15% / 20% versions of one.
7. **Include a low-probability, high-impact case.**
8. **End with actions,** not stories.

## Output
```markdown
# What-if analysis: <focal question> (horizon: ...)
| Scenario | Probability | Mechanism | Key assumptions | Implication |
|---|---|---|---|---|
## Actions
- Prepare / hedge / pivot: ...
## Signposts to watch
- Signal -> which scenario it points to · review date
```