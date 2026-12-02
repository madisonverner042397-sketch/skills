---
name: "product-requirements-doc"
description: "Write a product requirements document (PRD): problem, users, goals and non-goals, user stories, prioritized requirements, success metrics, risks, open questions. Use for PRDs, specs or feature briefs."
---

# Product Requirements Document

Produce a PRD that engineering, design and stakeholders can act on, grounded in what the user actually knows.

## Clarify first (one batch, max 3 questions, only if missing)
- What problem, for whom, and how do we know it's real (data, feedback, request)?
- What does success look like, measurably?
- Constraints: deadline, platform, budget, dependencies?

Don't invent user research, metrics or quotes. Mark unknowns as `[TBD]` and list them in Open Questions.

## Structure

1. **Title, owner, status, date, reviewers**
2. **Summary** — 3-4 sentences: the problem, who has it, what we'll build, the expected outcome.
3. **Problem** — the pain in the user's terms, with evidence (numbers, support tickets, feedback). Include what happens today (current workaround).
4. **Users** — primary and secondary personas or segments; their goal in this flow.
5. **Goals** — 2-4 outcomes, each measurable.
6. **Non-goals** — what this explicitly won't do. As important as goals; prevents scope creep.
7. **User stories / jobs** — "As a [user], I want [action] so that [outcome]," each with acceptance criteria in Given/When/Then or checklist form.
8. **Requirements** — table:

   | ID | Requirement | Priority (Must/Should/Could) | Notes |
   |---|---|---|---|

   Functional first, then non-functional (performance, accessibility, security, privacy, localization).
9. **UX notes** — key flows, states (empty, loading, error), links to designs if any.
10. **Success metrics** — primary metric with target and timeframe, guardrail metrics (what must not get worse), how it'll be measured.
11. **Rollout** — phases, flags, experiment design if relevant, launch criteria.
12. **Risks and mitigations**
13. **Dependencies**
14. **Open questions** — with owner and due date.

## Quality bar
- Every requirement is testable; vague words ("fast," "intuitive") get a number or example.
- Musts are truly must-haves; if everything is a Must, re-prioritize.
- Non-goals are present.
- Metrics have baselines or say baseline is `[TBD]`.
- A new engineer could read it and know what "done" means.

Deliver as a document the user can share and edit.