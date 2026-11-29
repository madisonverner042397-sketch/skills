---
name: "generator-evaluator-loop"
description: "Use for substantial work (code, documents, designs, research) where quality matters: set gradable criteria first, have a separate evaluator review the output, and hand off state across sessions."
---

# Generator-Evaluator Loop

Boosts agent productivity and quality by separating *doing* from *judging*. Research note: agents asked to grade their own work tend to praise it confidently even when it is mediocre; Anthropic's long-running harnesses use a planner, a generator and a separate evaluator, plus structured handoffs between sessions.

## When to use
- Multi-step builds, long documents, designs, research reports
- Anything that will run across several sessions or context resets
- Skip for one-shot answers

## Steps

1. **Plan - define done before starting.**
   - Break the work into chunks small enough to finish and check in one sitting.
   - Write 4-8 *gradable* criteria. Turn taste into checks: not "looks good" but "primary action visible without scrolling; no more than 2 typefaces".
   - For each criterion, say how it is verified (run the test, open the file, click through, check a source).

2. **Generate - one chunk at a time.** Finish a chunk fully before starting the next. No half-built features.

3. **Evaluate - with a separate judge.**
   - Preferred: a fresh subagent that sees only the criteria and the output, not the generator's reasoning.
   - Fallback (no subagents): switch roles explicitly, re-read the criteria cold, and grade each one PASS/FAIL with evidence.
   - The evaluator must *use* the output (run it, open it, follow the links), not just read the description of it.
   - Scoring: each criterion PASS/FAIL + one line of evidence. Default stance is skeptical.

4. **Revise** only the failed criteria, then re-evaluate. Stop after 3 rounds and report what remains failing rather than looping.

5. **Handoff - keep a progress file** (e.g. `PROGRESS.md`) updated after each chunk:
   ```
   Goal:
   Criteria: [list with PASS/FAIL]
   Done:
   Next step (exact):
   Known issues / decisions:
   ```
   On a new session or after a context reset, read this file first and continue from "Next step".

## Rules
- Never mark work complete without evaluator evidence for every criterion.
- "Done" claims require proof (test output, opened file, screenshot), not confidence.
- If criteria turn out wrong mid-way, change them openly and note why in the progress file.