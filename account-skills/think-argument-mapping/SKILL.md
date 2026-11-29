---
name: "think-argument-mapping"
description: "Map an argument as a structure: contention, reasons, the unstated co-premises each needs, objections and rebuttals, then flag weak links. Use when an argument or recommendation must be judged for soundness."
---

<!-- Adapted from thinking-framework-skills, github.com/product-on-purpose/thinking-framework-skills, Apache-2.0 -->

# Argument Mapping

In prose, a broken inference reads as smoothly as a sound one. Argument mapping lays out the main claim, the reasons for it, the unstated co-premises each reason depends on, and the objections, as a tree where every link is visible. Boundary: valid structure does not make the premises true; the map shows structure, not truth.

## When to use
- A recommendation must be checked before it's trusted.
- A persuasive case may hide a broken step or unstated assumption.
- A debate needs its structure explicit so people argue the same point.

## When not to use
- Simple claims with no real argument structure.
- Judging persuasiveness (this is logic, not rhetoric) or generating ideas.
- A single short presumptive argument ("an expert said so"): use `think-walton-argumentation-schemes`.

## Steps
1. **Contention:** the single main claim.
2. **Reasons:** each premise that directly supports it.
3. **Co-premises:** for each reason, the unstated assumption it needs to actually support the contention. Most hidden weakness lives here.
4. **Objections and rebuttals:** the strongest objections to the contention or to specific reasons.
5. **Flag weak links:** inferences that don't hold, and load-bearing premises with no support.

## Output
```markdown
# Argument map
**Contention:** ...
- **Reason 1:** ...
  - Co-premise 1a (unstated): ... [supported / unsupported]
  - Objection: ...
    - Rebuttal: ...
- **Reason 2:** ...
  - Co-premise 2a: ...
## Weakest links
1. <link> - why it fails or what would support it
## Verdict
Structure: holds / breaks at ... · Premises still to verify: ...
```

## Evidence and limits
Argument-mapping instruction shows some of the largest measured critical-thinking gains (van Gelder; effect sizes around 0.7-0.85), but for course-length practice, not a single map. Human research, not AI-validated.