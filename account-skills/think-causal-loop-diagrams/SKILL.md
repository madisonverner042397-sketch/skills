---
name: "think-causal-loop-diagrams"
description: "Build a signed causal loop diagram: close the feedback loops, sign each link, label loops reinforcing (R) or balancing (B), and read likely dynamics. Use when a situation keeps accelerating, stalling or overshooting."
---

<!-- Adapted from thinking-framework-skills, github.com/product-on-purpose/thinking-framework-skills, Apache-2.0 -->

# Causal Loop Diagrams

People narrate systems as one-way chains and drop the loop back. "More users, so more revenue" omits "...which funds acquisition, which brings more users": the cycle that actually drives behavior. This skill does one move: **close the feedback loops and sign them**, then read which loop dominates. The output is an argument about dynamics, not a prediction.

## When to use
- A variable plausibly feeds back on itself (growth funds growth; a fix recreates its problem).
- The puzzle is why something keeps accelerating, stalling, or overshooting and undershooting.

## When not to use
- One accumulating quantity with no loop: use `think-stocks-and-flows-reasoning`.
- Consequences that fan out and never loop back.
- The chain is genuinely linear. Say "no closed loop found" and stop; never invent a loop to fill the diagram.

## Steps
1. **List variables** that can rise or fall (users, spend, capacity, defect rate, morale), not events.
2. **Close loops:** follow each chain forward; if it returns to its start, it's a closed loop. If not, mark it linear and set it aside.
3. **Sign each link:** **+** if a rise in A pushes B up (same direction), **-** if it pushes B down.
4. **Label each loop:** even number of negatives = **reinforcing (R)**, amplifies (spiral). Odd number = **balancing (B)**, counteracts (goal-seeking). Number them R1, B1...
5. **Mark delays.** A delay in a balancing loop turns goal-seeking into oscillation or overshoot.
6. **Read the behavior:** which loop dominates now? R dominant = spiral (vicious or virtuous); B dominant = goal-seeking; delayed B = oscillation. Phrase as "if R1 dominates, expect...".
7. **Record the linear parts honestly** so the diagram doesn't overstate how much is feedback-driven.

## Output
```markdown
# Causal loop diagram: <situation>
Variables: ...
## Loops
| Loop | Path (with link signs) | Type | Delays |
|---|---|---|---|
| R1 | Users -(+)-> Revenue -(+)-> Ad spend -(+)-> Users | Reinforcing | Ad spend to users: weeks |
## Linear chains (no loop)
- ...
## Dynamics read-out (argument, not forecast)
- Dominant loop now: ... because ...
- Expected behavior: spiral / goal-seeking / oscillation
- What would shift dominance: ...
```
Optionally add a Mermaid `flowchart LR` with `-- + -->` and `-- - -->` edge labels.

## Evidence and limits
The failure this targets is well documented: people misperceive feedback and accumulation (Sterman 1989; Sweeney and Sterman 2000). Evidence that drawing the diagram fixes it is moderate and conditional, and diagrams can be subjective (Schaffernicht 2010). All human-subject research, not validated on AI agents. Claim: it makes loop structure explicit; it does not predict the system.