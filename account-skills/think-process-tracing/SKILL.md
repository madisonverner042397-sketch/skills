---
name: "think-process-tracing"
description: "Decide which of several rival explanations caused one outcome by typing each piece of evidence (hoop, smoking gun, straw in the wind, doubly decisive) against each rival's causal chain."
---

<!-- Adapted from thinking-framework-skills, github.com/product-on-purpose/thinking-framework-skills, Apache-2.0 -->

# Process Tracing

When several stories compete to explain one event, the instinct is to tally evidence and pick the biggest pile. Process tracing refuses the tally: it weighs each piece of evidence by its **power to eliminate or confirm** a story. One decisive observation outranks any amount of weak support.

## When to use
- One outcome, at least two genuine rival explanations: an incident with competing root causes, a churn spike, a lost deal, a metric anomaly.
- Mechanism-level evidence (logs, timestamps, documents, who knew what when) exists or can be obtained.

## When not to use
- Only one story on the table (nothing to discriminate).
- "Does X generally cause Y?" across many cases; this is for one case.
- All available evidence is weak. Then the honest answer is "non-diagnostic" plus the observation that would discriminate, never a manufactured winner.
- Don't let it become a consistency-scoring matrix (Analysis of Competing Hypotheses, whose controlled record with analysts is null-to-negative).

## Evidence types
| Type | If the rival is true, must we see it? | Could rivals also produce it? | Effect |
|---|---|---|---|
| **Hoop** | Yes | Yes | Failing it eliminates the rival; passing keeps it alive |
| **Smoking gun** | No | No | Finding it strongly confirms; absence barely hurts |
| **Straw in the wind** | No | Yes | Weak nudge only |
| **Doubly decisive** | Yes | No | Confirms one, eliminates others (rare; aim for it) |

## Steps
1. **Outcome and case** in one line.
2. **Rivals:** at least two genuinely distinct explanations.
3. **Mechanism chain per rival:** step by step, how it would have produced this outcome.
4. **Expected fingerprints per step, written before grading evidence.** This blocks after-the-fact inflation.
5. **Type each evidence item per rival** using the table.
6. **Update item by item:** a single failed hoop eliminates a rival, however much weak support it had.
7. **Read honestly:** surviving explanation and residual uncertainty, or "non-diagnostic".
8. **Name the most decisive missing observation.**

## Output
```markdown
# Rival-explanation ledger: <outcome>
## Rivals and mechanism chains
- R1: step -> step -> outcome · expected fingerprints: ...
- R2: ...
## Evidence
| Item | R1 type / result | R2 type / result |
|---|---|---|
## Status
R1: alive / eliminated / confirmed · R2: ...
Surviving explanation: ... (residual uncertainty: ...)
Most decisive missing observation: ...
```

## Evidence and limits
Rich methodological literature (Van Evera 1997; George and Bennett 2005; Collier 2011; Bennett and Checkel 2015; Fairfield and Charman 2017), but no controlled trial shows it improves judgment accuracy, for humans or agents. Use as a structured aid, not a guarantee.