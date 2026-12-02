---
name: "perspective-council"
description: "Use for hard questions, plans or decisions where one line of reasoning could miss something: run 3-4 different reasoning methods, make them rebut each other, then synthesize."
---

# Perspective Council

Widens an agent's view by forcing genuinely different *reasoning methods*, not just different role names.

Research note (checked 2026-11-26): in LLM debate studies, most of the gain comes from collecting several *independent* answers and comparing them, not from the arguing (Choi et al., NeurIPS 2025; Zhang et al. 2025). The arguing often hurts: seats drop correct answers to join the majority (Wynn et al. 2025; arXiv 2605.00914). What helps is real initial disagreement, changing position only for a checked reason, and confidence-weighted updates (Wu et al. 2025; Zhu et al., ACL 2026). When one model plays every seat, the seats are correlated, so treat the council as a structured second look, not as independent experts.

## When to use
- High-stakes or ambiguous decisions, designs, diagnoses, strategy
- When your first answer arrived fast and feels obvious
- Skip for simple facts or tasks with one verifiable answer: check it directly (run the code, open the source) instead of debating

## Steps

1. **Frame the question in one sentence.** State what a good answer must decide or produce.

2. **Pick 3-4 seats, each a different method** (choose the ones that fit):
   - *First principles* - rebuild from basic constraints, ignore convention
   - *Base rates / outside view* - how do similar cases usually turn out?
   - *Adversary / pre-mortem* - assume it failed; explain why
   - *Stakeholder* - argue from the user's or most-affected person's position
   - *Empiricist* - what evidence exists, what would change the answer, what can be tested cheaply?
   - *Simplifier* - what is the smallest thing that would work?
   Add one *neutral integrator* seat that does not argue.

3. **Round 1 - independent takes.** Each seat gives its answer in 3-5 sentences using only its method, plus a confidence (low / medium / high) and the one fact that most drives it. No seat sees the others yet. Write down the Round 1 tally before going on; it is the baseline the debate must beat.

4. **Round 2 - rebuttal (one round only).** Each seat names the single strongest flaw in another seat's take, and concedes one point it got wrong. Disagreement must be specific (a claim, a number, an assumption), never tone.
   - A seat may change its answer only by naming the exact step in its own Round 1 reasoning that was wrong. "The others disagree" or "that argument sounds stronger" is not a reason.
   - Mark every changed answer as a flip, with its reason.

5. **Synthesis by the integrator.**
   - Rescue check: list every Round 1 answer that disappeared in Round 2 and say whether it was refuted by a named error or just outvoted. An outvoted answer stays on the table.
   - Flip check: if the verdict overturns the Round 1 majority, cite the specific argument that justified it. If none, side with the Round 1 tally.
   - Weight seats by their stated confidence and the quality of their reason, not by headcount.
   - Where seats agree -> high confidence only if they reached it independently in Round 1; agreement that appeared only after Round 2 counts as medium
   - Where they still disagree -> name the crux and what evidence would settle it
   - Recommendation, with the main risk and the cheapest test

6. **Bias check.** Ask: did any seat rely on a stereotype or an unstated assumption about people? If so, correct it in the synthesis.

## Output format
```
Question: ...
Seats: [method list]
Round 1: one short paragraph per seat + confidence | tally
Round 2: one rebuttal + one concession per seat | flips with reasons
Verdict: recommendation | confidence | crux | dropped answers checked | cheapest test
```

## Rules
- Seats are methods, not celebrities or real people.
- No second rebuttal round: extra rounds add cost and tend to lock in early errors.
- If different models or real outside evidence are available, a seat backed by them is worth more than another persona of the same model.
- Never let the synthesis just average the views; it must pick, or say exactly what is unresolved.
- Keep the whole council under ~600 words unless the user asks for depth.