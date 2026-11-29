---
name: "contract-playbook-review"
description: "Build a negotiation playbook (preferred position, fallbacks, walkaway per clause) from past contracts or stated preferences, then review a new contract against it with ranked issues and redlines."
---

# Contract playbook review

Two phases. Skip Phase A if the user already has a playbook (load it and confirm it is current).

## Phase A: build the playbook
1. Confirm contract type (NDA, SaaS, supply, services, employment, lease) and the user's usual side.
2. Gather positions from the user's own sources only: signed past contracts (run cross-document-comparison in grid mode to see what they actually agreed), templates, and positions the user states.
3. For each clause record: preferred position, acceptable fallbacks in order, walkaway (never accept), why it matters, preferred wording with source, and who can approve going past a fallback.
4. Mark each position's origin: stated by user / seen in N of M past contracts / suggested by Claude (needs user approval). Never present a suggestion as the user's position.
5. Save it as a doc or Sheet so later reviews reuse it.

## Phase B: review a contract
1. Read the whole contract, including definitions, schedules and anything incorporated by reference. Note governing law and order of precedence.
2. For each playbook clause, find the matching text and classify it: matches preferred / within a fallback (say which) / outside fallbacks (escalate) / missing.
3. Separately list clauses the playbook does not cover that are unusual or one-sided.
4. Rank issues: walkaway breached, outside fallback, missing protection, within fallback, cosmetic.
5. For each issue give the contract quote and location, the playbook position, a proposed redline (preferred wording first, fallback second), and a one-line note to send the other side.

## Output
- Summary: overall risk in 2-3 sentences, the top 3 issues, and what needs someone's approval.
- Issue table: Clause | Contract says | Playbook | Status | Proposed redline | Note to counterparty.
- Make it a doc if the user will send or keep it.

## Rules
- Check every redline against the definitions; a changed defined term can break other clauses.
- Where the effect depends on governing law, say so; do not guess.
- Say once that this is contract analysis, not legal advice.