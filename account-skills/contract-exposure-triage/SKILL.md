---
name: "contract-exposure-triage"
description: "Triage a set of contracts against an event (tariffs, sanctions, new regulation, supplier insolvency, price spike, change of control): who bears the cost, exit routes, notice deadlines, ranked review list."
---

# Contract exposure triage

Goal: tell the user which contracts to look at first, why, and by when.

## 1. Pin down the event
- What happened or may happen, when it takes effect, and which goods, services, places or parties it touches. Look up current facts (rates, effective dates, scope) from primary sources and cite them.
- Note what is still uncertain.

## 2. Pick the clauses that decide exposure
Depending on the event: price and adjustment, change in law or tax, force majeure, hardship, delivery terms and Incoterms (who pays duties and when risk passes), termination (for convenience, for cause, change of control), material adverse change, indemnities, caps and exclusions, notice requirements, assignment, governing law and disputes.

## 3. Extract per contract
Use cross-document-comparison grid mode. One row per contract: counterparty, user's side, value and term, how the event hits it, the clause text and location for each relevant term, and any notice period with its trigger.

## 4. Score and rank
- Exposure: who bears the cost under the text (user, counterparty, shared, unclear), how much it is worth, and whether it can be passed on or exited.
- Urgency: earliest notice or action deadline. Compute deadlines only from the stated rule, show the math, and mark them calculated.
- Ranking puts urgency first, then exposure. Rows marked "unclear" go near the top: they need a lawyer.

## 5. Output
- Top of page: how many contracts reviewed, how many exposed, the next 3 deadlines.
- Priority list: Contract | Exposure | Who bears it | Exit or pass-through route | Deadline | Recommended next step.
- Make it a Sheet if there are more than ~10 contracts.

## Rules
- Never assume how force majeure or hardship applies; the result usually depends on the exact wording and governing law. Flag it.
- Name any contract that could not be read or is missing pages.
- Say once that this is contract analysis, not legal advice.