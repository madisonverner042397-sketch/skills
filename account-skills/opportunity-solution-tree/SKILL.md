---
name: "opportunity-solution-tree"
description: "Structure product discovery as an opportunity solution tree: one outcome, customer opportunities, several solutions each, and small assumption tests. Use when deciding what to build next."
---

# Opportunity Solution Tree

Map from a business outcome to customer opportunities to solutions to experiments, so choices are explicit and testable instead of a feature wishlist.

## Inputs to gather
- The **desired outcome**: one measurable product outcome the team can influence (e.g. "increase week-4 retention of new teams from 30% to 40%"), not a feature or a vague mission.
- **Evidence** about customers: interview notes, support tickets, reviews, analytics, sales notes. Use what the user provides; don't fabricate quotes or data.

## Build the tree

### 1. Outcome (root)
One outcome. If the user gives several, ask which matters most this quarter or build one tree each.

### 2. Opportunities
Customer needs, pain points or desires that, if addressed, would move the outcome. Phrase them from the customer's side: "I can't tell which tasks are blocking my teammates," not "add a dependency view."
- Ground each in evidence; tag it with its source.
- Group into parent and child opportunities (big theme → specific moments).
- Keep solutions out of this layer.

### 3. Prioritize opportunities
Compare siblings on: how many customers, how often, how painful, how much it moves the outcome, strategic fit. Pick one target opportunity to focus on.

### 4. Solutions
For the target opportunity, generate at least three distinct solutions, including a cheap/manual one. Avoid falling for the first idea.

### 5. Assumption tests
For each promising solution, list its riskiest assumptions by type: desirability (do they want it?), viability (does it work for the business?), feasibility (can we build it?), usability (can they use it?). Design the smallest test for each: a prototype test, fake door, concierge version, data query, or a few interviews. State what result would change the decision.

## Output
Render the tree as an indented outline (or a diagram if a whiteboard tool is available):

```
Outcome: ...
├─ Opportunity A (evidence: 7 interviews, 40 tickets)
│  ├─ A1 ...
│  │  ├─ Solution 1 → test: ...
│  │  ├─ Solution 2 → test: ...
│  │  └─ Solution 3 → test: ...
│  └─ A2 ...
└─ Opportunity B ...
```

Follow with: the chosen target opportunity and why, the tests to run first, and gaps in the evidence.

## Pitfalls
- Opportunities that are disguised solutions
- One solution per opportunity (no real comparison)
- Tests without a decision rule
- Outcomes the team can't influence (e.g. revenue for a single feature team)