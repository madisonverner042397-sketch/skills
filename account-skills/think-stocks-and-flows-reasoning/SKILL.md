---
name: "think-stocks-and-flows-reasoning"
description: "Separate an accumulating quantity (cash, debt, backlog, headcount, customers) from its inflows and outflows and judge its trajectory from the net flow, not one flow's direction."
---

<!-- Adapted from thinking-framework-skills, github.com/product-on-purpose/thinking-framework-skills, Apache-2.0 -->

# Stocks and Flows Reasoning

People misjudge accumulations. They confuse a **stock** (a level that builds up: cash, debt, customers, backlog, technical debt) with the **flows** that change it, and infer the stock's direction from one flow. Classic error: "the inflow is falling, so the stock is falling." Not while inflow still exceeds outflow: the stock keeps rising, just more slowly.

## When to use
- A quantity accumulates and the question is whether it's rising or falling.
- A flow's trend is being used to judge the stock ("churn dropped, so the base is growing").
- Before acting on an "it's getting better/worse" intuition about an accumulation.

## When not to use
- Nothing accumulates (a one-off event, a ratio with no stock).
- Feedback loops are the real question: use `think-causal-loop-diagrams`.

## Steps
1. **Name the stock** and its current level if known. Check it's a level, not a rate.
2. **List inflows** with rate and trend.
3. **List outflows** with rate and trend. Don't skip them; ignoring outflows is the common error.
4. **Net flow** = inflow - outflow. Gaining or losing now? Is the net flow itself growing or shrinking?
5. **Corrected trajectory:** what the stock actually does (rises, falls, plateaus, and roughly when), from the net flow.
6. **Name the naive intuition** it corrects and why that's wrong.

## Output
```markdown
# Stock-flow map: <stock>
Stock: <name>, level <value, date>
| Inflows | Rate | Trend |  | Outflows | Rate | Trend |
|---|---|---|---|---|---|---|
Net flow: <in - out> = <+/-> per <period>, trending <up/down>
Trajectory: <rises / falls / plateaus, when>
Naive read corrected: "<wrong conclusion>" is wrong because <reason>
Assumptions and missing data: ...
```
When the user gives numbers, compute net flow and projections with code, not mental math.

## Evidence and limits
Strong evidence that the error is real, even among highly educated people (Sterman's accumulation experiments; Cronin, Gonzalez and Sterman 2009; Meadows, *Thinking in Systems*), and that making the structure explicit removes it on a given problem. Not a claim of broad systems-thinking transfer. Human research, not AI-validated.