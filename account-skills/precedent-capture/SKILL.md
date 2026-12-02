---
name: "precedent-capture"
description: "File finished work (contracts, letters, memos, clauses, research) into a tagged precedent library in Google Drive, and search it before starting similar work. Use after finishing reusable work or for 'have I done this before?'."
---

# Precedent capture

A personal precedent bank: finished work goes in tagged, and new work starts by checking it.

## Setup (first use only)
- Ask once where the library lives. Default: a Google Drive folder named "Precedent Library" holding an index file ("Precedent Index"), a Google Sheet if the connector can make one, otherwise a doc with a table.
- If Drive is not connected, say so, suggest connecting it, and meanwhile give the entry as a copyable block.
- Read the existing index before writing, and add rows. Never rewrite or remove rows the user did not ask to change.

## Capture: when to offer
At the end of work that is final and likely to be reused (a signed or sent contract, a letter that worked, a negotiated clause, a research memo, a template). Offer in one line; do not file without a yes. Skip drafts unless the user wants them kept.

## Capture: the entry
One index row per item:
- Title, date, type (contract, letter, memo, clause, research, template)
- Subject and purpose in one line
- Tags: practice area or topic, the user's side or role, counterparty type, jurisdiction, industry, value band if relevant
- Key positions or takeaways: what was agreed, what worked, what to avoid next time. Label each as the user's words or Claude's summary.
- Outcome if known (signed, accepted, rejected, won, pending)
- Link to the file in Drive, and its status (final / executed / sent)
- Related entries, if any

Confidentiality: ask whether names or figures should be kept, generalized ("mid-size SaaS vendor", "$1-5M"), or removed before filing. Never put passwords, ID numbers or account numbers in the index.

## Retrieve: before similar work
When the user starts work the library might cover, or asks "have I done this before?":
1. Search the index by tags and keywords, including synonyms.
2. Open the best 1-3 matches and read them; do not rely on the index row alone.
3. Report what was done before, what differs this time (side, jurisdiction, value, date), and anything stale (old law, outdated rates, superseded templates).
4. Reuse wording only after checking it fits the new facts. Say which precedent it came from.
5. If nothing matches, say so in one line and carry on.

## Upkeep
- When an entry is superseded, mark it superseded and link the newer one; keep the old row.
- If the user says an entry was wrong or should go, edit or remove exactly that entry.