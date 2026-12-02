---
name: "blind-ladder-of-inference"
description: "Use when a conclusion feels obvious, when two people read the same facts differently, when 'clearly' or 'obviously' appears in reasoning, or to trace how a belief formed (Argyris's Ladder of Inference)."
---

# Blind Ladder of Inference

Chris Argyris (first in *Reasoning, Learning, and Action*, 1982; the familiar seven-rung version was popularized in *The Fifth Discipline Fieldbook*, Senge et al., 1994): between raw data and action you climb an invisible ladder:

1. Observable data (everything available)
2. **Selected** data (what you noticed)
3. Meanings added (interpretation)
4. Assumptions made
5. Conclusions drawn
6. Beliefs adopted
7. Action taken

Two blind spots: the climb is instant and unconscious, and the **reflexive loop**: existing beliefs decide which data you select at rung 2, so each climb reinforces the last. Conclusions feel like "just seeing what's there."

## When to use
- "Obviously the bug is in X" / "clearly the user wants Y": obviousness is a ladder smell
- Disagreements where both sides cite "the facts"
- Debugging a wrong earlier conclusion: find the rung that failed
- Reviewing an inherited diagnosis before acting on it

## Procedure (climb down)
1. **State the conclusion,** then descend: what assumptions does it stand on? What interpretation? What *selected* data?
2. **Recover the discarded data:** what wasn't selected? (Skimmed log lines, passing tests, the disconfirming quote.) Most blind spots live at selection.
3. **Test the load-bearing rung:** for each assumption, ask "observable, or added?" Turn added meaning back into a checkable question.
4. **Make the ladder visible:** "I'm concluding X because I noticed A and assumed B; what am I missing?" and ask for the other person's ladder. Pair advocacy with inquiry.

## Quick reference
| Smell | Check |
|---|---|
| "Obviously / clearly / of course" | Descend: which rung makes it obvious? |
| Conclusion arrived instantly | Rung 2 selection: list the unselected data |
| Same data, different conclusions | Compare ladders rung by rung, not conclusions |
| Belief older than the evidence | Reflexive loop: re-select from raw data |

## Common mistakes
- Arguing at the conclusion rung. Conclusions can't be reconciled; ladders can.
- Climbing down one rung and stopping; assumptions usually stack 2-3 deep.
- Treating your selected data as "the data".