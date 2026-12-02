---
name: "skill-tuning-loop"
description: "Use when improving an existing SKILL.md with evidence: run it on test tasks, score, make small add/delete/replace edits, keep only edits that beat a held-out check."
---

# Skill Tuning Loop

Treat the skill file like trainable weights: change it in small steps and keep a change only when a held-out test proves it helped. This replaces "rewrite the skill and hope".

Adapted from the SkillOpt paper (Microsoft Research, arXiv 2605.23904). The full tool is `pip install skillopt` and needs Python plus model API keys. This skill is a manual, lighter version an agent can run with subagents.

## Inputs (stop and gather these first)

- The target SKILL.md.
- 8 to 30 realistic tasks, each with a way to score it: exact answer, code check, or a short pass/fail checklist.
- Split the tasks three ways: **train** (used to find problems), **selection** (used only to accept or reject edits), and **test** (touched once, at the end, to report the real result). A 2:1:2 split is a fine default for small sets. Never look at selection or test failures while proposing edits.
- Keep two extra files outside the skill: a **rejected-edits list** and a **meta notes** file (see step 7). Neither ships with the skill.

## Loop

1. **Baseline.** Run the current skill on every selection task. Use a fresh subagent per task that sees only the skill and the task. Score and record the result.
2. **Rollout.** Run the skill on a batch of train tasks and score each one.
3. **Reflect.** Read the meta notes and rejected-edits list first. Then review failures and successes in separate groups (about 8 rollouts per group). For each failure, name the *procedural* cause (missing step, wrong tool choice, bad output format, unclear trigger). From successes, propose only edits that reinforce a working pattern the skill does not already state. Never just write the right answer into the skill, and only patch gaps: do not duplicate what the skill already says.
4. **Propose and merge edits.** Write each as `append | insert_after <target> | replace <target> | delete <target>`, with the exact text, a one-line reason, the source (failure or success), and a support count (how many rollouts back it). Merge failure edits, then success edits, then both together, dropping duplicates and contradictions. When two edits conflict, the failure edit wins.
5. **Budget and rank.** Start at up to 4 edits per round and taper to 2 in the last rounds. Rank candidates by impact across many tasks, complementarity with the other picks, generality (no hard-coded task values), and actionability. Keep total change per round to about 10% of the skill.
6. **Gate.** Re-run selection with the edited skill. Accept only if the score is **strictly higher**; ties are rejected. Otherwise revert, and log the failure pattern, the edit tried, and the score drop in the rejected-edits list. Record each version's score by a version label so you never re-score an identical file.
7. **Slow review at the end of each pass** (a pass is 3 to 5 rounds). Run the previous pass's skill and the current one on the same ~20 train tasks and sort each task into improvement, regression, persistent failure, or stable success (the `skill-version-diff` skill does this). Write the longer-term lessons into a protected section of the skill marked `<!-- SLOW_UPDATE_START -->` and `<!-- SLOW_UPDATE_END -->`. Round-level edits never touch that section. The rewritten skill must still pass the gate. Then update the meta notes: which kinds of edits helped or hurt, what level of abstraction worked, and regression risks to watch.
8. **Repeat** for 2 to 4 passes, or stop early when a full pass accepts nothing.
9. **Export.** Score the best skill once on the untouched test split. Deliver the skill, the test score next to the baseline test score, a changelog of accepted edits with before/after selection scores, the rejected list, and the meta notes.

## Gotchas

- Small validation sets are noisy. Require at least a one-task gain, and re-run before accepting a close call.
- A model grading its own skill's output is lenient. Prefer code checks or a separate grader with a fixed checklist.
- Keep edits general. If an edit only helps one specific task, it is overfitting.
- Most real gains come from a few accepted edits (the paper's median was 1 to 4, ending near 900 tokens). A skill that keeps growing is a warning sign.
- This works best when tasks have an objective scorer. For subjective skills (voice, personality), write a fixed rubric and use a separate grader, and expect noisier gates.
- A tuned skill can carry habits specific to its training tasks or model. Before reusing it elsewhere, run `skill-transfer-check`.
- Cost grows with tasks x rounds. State the expected number of runs before starting.

## Source

SkillOpt demo video by zisu Huang (youtu.be/JUBMDTCiM0M, May 24, 2026); paper arXiv 2605.23904; code github.com/microsoft/SkillOpt. From the paper: the loop structure, bounded edits with a 4-to-2 decaying budget, separate failure/success reflection with failure-first merging, support counts, the ranking criteria, the strict validation gate (ties rejected), the epoch-local rejected-edit buffer, the protected slow-update region, the four-bucket comparison on ~20 fixed tasks, the optimizer-only meta notes, and train/selection/test splits. This skill's own defaults: the task counts, the 2:1:2 split, pass length, and the subagent setup. The paper's own split sizes are inconsistent (4:1:5 in one place, 2:1:7 in another). The pip package and repo link above were not confirmed against the paper page.