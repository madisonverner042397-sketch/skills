---
name: "think-walton-argumentation-schemes"
description: "Evaluate one short presumptive argument (expert opinion, analogy, sign, cause, consequences, popular practice, slippery slope) by naming its scheme and putting that scheme's critical questions to it."
---

<!-- Adapted from thinking-framework-skills, github.com/product-on-purpose/thinking-framework-skills, Apache-2.0 -->

# Walton Argumentation Schemes

Most everyday arguments are presumptive, not proofs: an expert says X, so presumably X. Douglas Walton showed these come in a set of stereotyped patterns, each legitimate when its conditions hold and each with its own typical ways of failing. Move: **classify the scheme, then probe it with that scheme's standard critical questions.** The result is a burden-of-proof read (does the presumption survive?), not "valid/invalid".

## When to use
- A single short argument resting on an authority, an analogy, a slippery slope, a consequence, or "everyone does it".
- To block both naive acceptance ("an expert said it") and naive dismissal ("appeal to authority, ignore").

## When not to use
- Multi-premise arguments: use `think-argument-mapping`.
- Deductive proofs or statistical results; they aren't schemes.

## Critical questions for common schemes
| Scheme | Critical questions |
|---|---|
| Expert opinion | Is E a real expert? In this field? Did E actually say X? Is E credible and unbiased? Do other experts agree? Is X consistent with the evidence? |
| Analogy | Are the cases similar in the respects that matter? Are there relevant differences? Is there a counter-analogy? |
| Sign | How strong is the link between sign and conclusion? Could other things explain the sign? |
| Cause to effect | How strong is the causal link? Is there evidence for it? Could something interfere? |
| Consequences | How likely are the consequences? Is there evidence? Are there opposite consequences to weigh? |
| Popular opinion/practice | Is it really widely accepted? By whom? Is there a reason popularity tracks truth or wisdom here? |
| Slippery slope | Is each step likely? What stops the slide? Is the endpoint really bad? |
| Practical reasoning (goal, so do A) | Are there other ways to reach the goal? Is A feasible? Are there side effects? Conflicting goals? |

## Steps
1. **Gate:** confirm it's a single short presumptive inference; otherwise route out and stop.
2. **Restate:** conclusion plus stated premises.
3. **Classify:** name the scheme, the runner-up, and your confidence. Mis-typing is common (even the five most common schemes separate at only 63-91% accuracy in Feng and Hirst 2011), and every later step depends on it.
4. **Fill the premise slots** to expose the implicit premises.
5. **Ask each critical question:** answered, open, or defeated, and who carries the burden.
6. **Verdict:** STANDS, STANDS-PENDING (name the open questions), or FALLS. Name the single question that most controls it.

## Output
```markdown
# Scheme critique: <argument>
Restated: conclusion ... because premises ...
Scheme: <name> (runner-up: <name>; confidence: high/medium/low)
Implicit premises: ...
| Critical question | Status | Burden on |
|---|---|---|
Verdict: STANDS / STANDS-PENDING / FALLS
Binding open question: ...
```
Never present the scheme name as a refutation, or an answered checklist as proof of soundness.

## Evidence and limits
Deep theoretical literature (Walton 1996; Walton, Reed and Macagno 2008) and AI-and-law formalizations; classroom studies show benefits from weeks of instruction (Song and Ferretti 2013). No study measures one-off application accuracy, and nothing is validated on AI agents.