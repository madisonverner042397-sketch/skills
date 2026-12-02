---
name: "cross-document-comparison"
description: "Extract the same terms from many contracts or documents into one grid, find patterns and outliers, or trace a point across drafts (did they ever accept X?). Use for clause comparison, precedent checks, redline history."
---

# Cross-document comparison

Two modes; pick from the request.
- Grid mode: many documents, same questions ("compare the liability caps across these 12 contracts").
- Position-history mode: one negotiation across drafts, redlines and emails ("did they ever accept a 2-year non-compete?").

## Grid mode
1. Define fields before reading. Each field: name, what counts, format (for example, "Liability cap: amount or multiple of fees; 'uncapped' if none; note carve-outs"). Propose fields if the user gave only a topic; ask only if the choice changes the work a lot.
2. Add facets that make the comparison meaningful: the user's side (buyer/seller, licensor/licensee), date, counterparty, value, jurisdiction, status (draft or executed).
3. Read each document fully. Follow defined terms and cross-references; amendments override originals.
4. One row per document: value, exact short quote, location. Use "Not addressed" (searched, absent) or "Unclear" (present but ambiguous, explain why). No blanks.
5. Analyze: usual position, range, outliers, and differences by facet ("as buyer, caps at 1x fees in 7 of 9 deals; both exceptions were over $50M"). Give counts, not "most". With small sets, say the pattern is thin.
6. Output: findings first, then the grid as a Sheet (or a table if small), with sources.

## Position-history mode
1. Order every draft, redline, markup and related email by date, and note who sent each turn.
2. For the point in question, record per turn: wording, who proposed it, the other side's response (accepted, rejected, countered, silent), source.
3. "Accepted" means the counterparty's own draft or written words contain it, or they left it unchanged in a turn they otherwise marked up. Silence, or a draft they never marked up, is not acceptance; label it as such.
4. Answer directly (yes / no / partly) with the turn and cite, then the trail oldest first. Give the final executed wording if available.
5. Flag missing turns (a draft referenced but not provided).

## Both modes
- Before sending, recheck every outlier and the rows behind the headline answer against the source.
- Say once that this is document analysis, not legal advice.
- Work only from files the user provides or a connected Drive or mailbox; never infer contents from file names.