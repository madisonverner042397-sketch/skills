---
name: "skill-version-diff"
description: "Use when comparing two versions of a skill, prompt or system prompt on the same tasks to see what improved, regressed, or stayed broken before keeping the change."
---

# Skill Version Diff

A single average score hides trade-offs. A new version can gain three tasks and quietly break one that matters. This skill compares two versions task by task and sorts every result into one of four buckets, so you can see exactly what a change did.

## When to use

- After editing a skill, prompt, CLAUDE.md, or agent persona, before keeping the edit.
- At the end of each pass in `skill-tuning-loop`.
- When a skill or character "feels different" and you want evidence rather than impressions.

Not for: picking between many candidate prompts at once (run a normal eval), or judging a single version in isolation.

## Inputs

- Version A (old) and version B (new) of the file.
- A fixed sample of about 20 tasks. Take them from training or practice tasks, never from a held-out test set you plan to report on.
- A scorer for each task: exact answer, code check, or a short pass/fail checklist applied by a separate grader.

## Steps

1. **Freeze the setup.** Same tasks, same order, same model, same effort level, same harness for both versions. Write these down.
2. **Run both versions.** Use a fresh subagent per task per version that sees only the file and the task. If scores are noisy, run each task twice and count a pass only if both runs pass.
3. **Bucket every task.**
   - Improvement: failed on A, passes on B.
   - Regression: passed on A, fails on B.
   - Persistent failure: fails on both.
   - Stable success: passes on both.
4. **Read regressions first.** For each one, find the line or edit in B that caused it (diff A and B and match against the transcript). A regression with a clear cause is fixable; one without is often noise, so re-run it.
5. **Mine the other buckets.** Persistent failures are the best candidates for the next edit. Stable successes show behavior that must be protected: note the lines that produce it so later edits don't remove them.
6. **Decide.** Keep B, keep B with a targeted fix for a regression, or revert to A. A net gain does not override a regression on a task that matters more than the others.
7. **Report** in this format:

```
Setup: <model, effort, harness, n tasks, runs per task>
| Bucket | Count | Tasks |
| Improvement | | |
| Regression | | |
| Persistent failure | | |
| Stable success | | |
Net: A x/n -> B y/n
Regression causes: <task: line or edit responsible>
Protect: <lines behind stable successes>
Next edit candidates: <from persistent failures>
Decision: keep | keep with fix | revert
```

8. **Verify.** Re-run any task whose bucket decided the outcome. If it flips, treat the result as noise and say so.

## Gotchas

- With 20 tasks, a difference of one is usually noise. Look for patterns across buckets, not a single flip.
- A model grading output from a prompt it wrote tends to be lenient. Use a separate grader with a fixed checklist.
- Reusing the test set here quietly turns it into a training set. Keep them apart.
- For persona or voice changes, the checklist must name concrete behaviors ("asks one question at most", "no em dashes"), not "sounds right".

## Provenance

From the source: comparing the previous and current skill on the same ~20 sampled training tasks and sorting results into improvements, regressions, persistent failures and stable successes, which SkillOpt uses to drive its slow update. Added here: the frozen-setup rule, the double-run noise check, mapping regressions to specific edits, the protect list, the report format, the decision rule, and use for prompts and personas.

Source: "SkillOpt: Executive Strategy for Self-Evolving Agent Skills", Yang et al. (Microsoft, SJTU, Tongji, Fudan), arXiv 2605.23904, May 25, 2026. https://huggingface.co/papers/2605.23904