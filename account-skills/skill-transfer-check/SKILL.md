---
name: "skill-transfer-check"
description: "Use before reusing a tuned skill or prompt on a different model, harness (Claude Code, Codex, chat) or task type, to confirm it still helps there instead of assuming it transfers."
---

# Skill Transfer Check

A skill tuned in one setting can carry habits that only make sense there: a tool name, a file path, a quirk of one model, values from one dataset. This skill measures whether a skill still helps in a new setting and finds the lines that don't travel.

## When to use

- Moving a skill to a different model (bigger, smaller, other vendor).
- Moving between harnesses: Claude Code, Codex, plain chat, an API agent.
- Applying a skill to a related but different task family.

Not for: improving the skill (use `skill-tuning-loop`), or comparing two versions in the same setting (use `skill-version-diff`).

## Inputs

- The skill file, unchanged.
- Where it was tuned: model, harness, task family. Ask if unknown.
- The target setting.
- 10 to 30 tasks from the target setting, each with a scorer.

## Steps

1. **Write down source and target.** Note which of model, harness, and task family changed. Expect the least risk when only the model size changed within one family, more for a harness change, and the most for a new task family.
2. **Render, don't rewrite.** Put the skill into the target's format (a SKILL.md for Claude Code or Codex, a system prompt section for chat) without changing its content. Any content change makes the check meaningless.
3. **Run two arms on the target tasks:** no skill, and with the skill. Fresh subagent per task, same model and settings for both arms.
4. **Classify the result.** Transfers: clear gain over no skill. Neutral: within noise (about one task on a small set). Harmful: worse than no skill.
5. **Audit for source-specific lines.** List every line that names a specific tool, path, command, model behavior, or dataset value, and every line about an output format the target doesn't use. Mark each as portable, needs translating, or drop.
6. **Act on the result.**
   - Transfers: keep as is, and record the validated setting.
   - Neutral or harmful: make a copy, translate or drop the flagged lines, and re-run step 3. If it's still not helping, run `skill-tuning-loop` on target tasks, starting from this copy.
7. **Record** a short validation note with the skill: settings it was checked on, score with and without the skill, date.
8. **Verify.** Re-run any task that decided the classification. If the result flips, call it neutral.

## Gotchas

- Don't edit during the check. Measure first, change second.
- In the source paper, gains held up well when moving to smaller models of the same family and across harnesses, but were small when moving to a different task family (about +1 to +4 points). Treat a new task family as close to a fresh start.
- A large skill that helps on the source can crowd context on a small model. Watch for longer, less focused outputs.
- The no-skill arm is required. Without it you can't tell "the skill helps" from "the task is easy".

## Provenance

From the source: deploying the same tuned skill file unchanged to other models, harnesses (rendered as a per-task SKILL.md in Codex or Claude Code) and benchmarks; the comparison against no skill; the observation that transfer was positive but smaller across task families; and the paper's warning that skills can encode training-specific heuristics needing held-out checks. Added here: the risk ordering, the source-specific line audit, the copy-translate-recheck path, the validation note, and the noise rule. The paper's transfer results were reported on GPT and Qwen models; they were not verified here for other vendors.

Source: "SkillOpt: Executive Strategy for Self-Evolving Agent Skills", Yang et al. (Microsoft, SJTU, Tongji, Fudan), arXiv 2605.23904, May 25, 2026. https://huggingface.co/papers/2605.23904