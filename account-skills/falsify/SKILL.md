---
name: "falsify"
description: "Test a hypothesis by trying to disprove it: state it precisely, list rival explanations, define what would refute each, gather and grade evidence. Use for debugging theories, research claims or 'is X true?'."
---

# Falsify

Confidence comes from surviving serious attempts to prove a claim wrong, not from collecting agreeable evidence.

## 1. State the hypothesis precisely
Rewrite it so it could be wrong: specific, measurable, with scope and time. "The new cache made checkout faster" → "Median checkout latency dropped by ≥ 20% after the cache deploy on Nov 3, for logged-in users, and the drop is caused by the cache."

## 2. List rival explanations
At least two plausible alternatives that would produce the same observations: coincident changes, seasonality, measurement artifacts, selection bias, reverse causation, chance. Include "the effect isn't real."

## 3. Predict what would refute each
For the main hypothesis and each rival, write what you'd expect to see if it were true and what would rule it out. Prefer tests where the hypotheses predict different results.

| Explanation | If true, we'd see | Would refute it |
|---|---|---|
| Cache caused it | Drop only on cached endpoints; reverts if cache disabled | Same drop on uncached endpoints |
| Traffic mix changed | Share of mobile users shifted | Mix unchanged |

## 4. Gather evidence, aiming to refute
Look first for the evidence that would break the hypothesis. Run the query, the experiment, the A/B toggle, the search for contradicting sources. Record everything, including results you didn't want.

## 5. Grade the evidence

| Grade | Examples |
|---|---|
| Strong | Controlled experiment or A/B test; reproducible measurement; multiple independent primary sources |
| Moderate | Before/after with rivals checked; one solid primary source; consistent observational data |
| Weak | Anecdote, single unreplicated result, secondary sources citing each other, correlation without rivals ruled out |
| None | Assertion, vibes, "everyone knows" |

Watch for: confirmation bias, survivorship bias, small samples, p-hacking or many comparisons, base rates ignored, and sources with a stake in the answer.

## 6. Verdict
- **Survives**: serious refutation attempts failed; state remaining caveats
- **Refuted**: the evidence contradicts it; say which rival fits better
- **Undetermined**: evidence is weak or tests weren't possible; name the decisive test

Report the precise hypothesis, the rivals table, the evidence with grades, and the verdict with a confidence level. Don't upgrade "not refuted yet" to "proven."