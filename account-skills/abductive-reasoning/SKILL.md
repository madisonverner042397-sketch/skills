---
name: "abductive-reasoning"
description: "Inference to the best explanation: generate rival hypotheses for a surprising observation, score them on coverage, simplicity, prior and predictive power, and name the test that separates them."
---

<!-- Adapted from deciqAI Knowledge Skills (open source, github.com/deciqAI) -->

# Abductive Reasoning

Abduction, inference to the best explanation, is the mode of reasoning that introduces new ideas (Peirce, 1903): *the surprising fact C is observed; if A were true, C would be a matter of course; so there is reason to suspect A.* "Best" carries the weight: consistent with the evidence isn't enough; the hypothesis must beat rivals (Harman 1965; Lipton 2004).

## When to use
- A surprising observation needs explaining (bug, symptom, outage, customer behavior, anomaly).
- Someone treats "consistent with X" as proof of X.
- A team converged on one explanation without listing alternatives.

Not when: the problem is deductive, or you can measure the answer directly.

## Coach mode (user new to this)
One step at a time, waiting for replies: explain in one line; check fit; ask for the surprising observation; generate and score alternatives with them; close with the chosen hypothesis, the closest rival, and the test that separates them.

## Steps
1. **Observation:** what was expected vs what happened.
2. **Generate at least 3 candidates plus H_unknown** (the explanation not yet thought of). Use domain knowledge, inversion, failure modes, base rates.
3. **Score each:** Coverage (explains all the evidence?), Simplicity (fewest extra assumptions?), Prior (how plausible before this evidence?), Predictive power (makes new testable predictions?).
4. **Select** the best overall, and say why it beats the runner-up.
5. **Discriminating test:** what would confirm it, refute it, and separate it from the runner-up.
6. **Commit provisionally** with an update trigger; if the test fails, go back to step 2.

## Output
```markdown
# Abductive inference: <observation>
Expected vs actual: ...
| Hypothesis | Coverage | Simplicity | Prior | Predictive power |
|---|---|---|---|---|
| H1 | | | | |
| H_unknown | - | - | - | - |
Best explanation: ... · beats runner-up because ...
Test: predicts ... / refuted by ... / separates from runner-up by ...
Provisional action: ... · Update trigger: ...
```

## Red flags
Only one hypothesis considered; picked the first that matched; no H_unknown; no discriminating test; conclusion stated as proven; explanation needs unacknowledged coincidences.

Related: `think-process-tracing` when evidence can be typed against each rival's mechanism; `falsify` to try to break the chosen hypothesis.