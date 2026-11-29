---
name: "think-natural-frequency-bayesian"
description: "Turn a base-rate or 'given a positive, how likely is it really' question into natural frequencies over a concrete population (e.g. 9 of 1,000) to get the right answer and expose base-rate neglect."
---

<!-- Adapted from thinking-framework-skills, github.com/product-on-purpose/thinking-framework-skills, Apache-2.0 -->

# Natural Frequency Bayesian Reasoning

People, experts included, reason badly about conditional probabilities given as percentages because they neglect the base rate. Restating the same facts as counts in a concrete population makes the answer nearly visible.

Example: a condition affects 1% of people; a test catches 90% of cases and wrongly flags 9% of people without it. Out of 1,000 people: 10 have it, 9 test positive. Of the 990 without it, about 89 also test positive. So of about 98 positives, only 9 truly have it: **about 9%**, not 90%.

## When to use
- Interpreting a test or screening result (medical, fraud, security, lead scoring, A/B).
- Any "given a positive signal, what's the real chance it's true?" question.
- Explaining risk so people don't over-read a positive.

## When not to use
- You don't have real input rates and would have to invent them.
- There's no conditional structure to the question.

## Steps
1. **State the question precisely:** usually P(condition | positive), not P(positive | condition), which people confuse it with.
2. **Gather real inputs:** base rate, hit rate (sensitivity), false-positive rate. If any is unknown, say so and stop, or label the numbers clearly as illustrative. Never fabricate them.
3. **Build a frequency tree** over a round population (1,000 or 10,000).
4. **Compute** true positives / all positives, with code if the numbers aren't trivial.
5. **Name the wrong intuition** (usually an answer near the hit rate) and why it's wrong.

## Output
```markdown
# Natural-frequency breakdown: <question>
Inputs: base rate __ (source) · hit rate __ (source) · false-positive rate __ (source)
Out of 1,000:
- Have it: __ -> test positive: __ (true positives)
- Don't have it: __ -> test positive: __ (false positives)
All positives: __ · Probability it's real given a positive: __ / __ = __%
Common wrong answer: __% because base-rate neglect
What would change it: a second independent test, a higher-risk group, ...
```

## Evidence and limits
Frequency formats roughly tripled correct Bayesian answers in the original study, 16% to 46% (Gigerenzer and Hoffrage 1995); a meta-analysis found about 4% vs 24% on average (McDowell and Jacobs 2017), so most people still get it wrong even this way. For two sequential tests, one preregistered trial found odds and likelihood ratios did better (Schulz, Wegwarth and Giese 2025). Human research, not AI-validated. Not medical advice; a clinician interprets real test results.