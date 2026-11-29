---
name: "document-chronology"
description: "Build a sourced timeline from documents, emails or a matter folder, every entry cited, date conflicts and gaps flagged. Use for timelines, chronologies, matter overviews, disputes or incident reviews."
---

# Document chronology

## 1. Scope
- Confirm the subject (a matter, dispute, client, project, person) and the document set. Default: everything provided.
- Read every document fully. For emails, use headers (sent date, from, to) and the quoted earlier messages.

## 2. Extract events
For each event capture: date as written, normalized date (YYYY-MM-DD), certainty, actor(s), event (one plain past-tense sentence), source (doc and page or section, or email subject and sent date), and a short quote if the wording matters.
- Certainty: exact / approximate ("early March 2024") / inferred (say from what) / undated.
- Separate when something happened from when it was documented. A letter dated 10 May saying "on 2 May we delivered" gives an event on 2 May, source dated 10 May.
- List stated future dates (notice periods, expiry, renewal, limitation dates) under "Key dates and deadlines". Compute a derived deadline only when the rule is in the document; show the math and mark it calculated.
- Ambiguous formats (03/04/2024): resolve from context (other dates in the same document, locale). If unresolved, flag it.

## 3. Merge and check
- Merge duplicate reports of one event; keep all cites.
- Conflicts: same event, different dates or accounts. Show both; never pick silently.
- Gaps: long silences, missing replies, documents referenced but not in the set ("per our call of 5 June" with no record).

## 4. Output
- Overview first: 3-5 sentences on what happened, the main actors, and status as of the latest document.
- Timeline: Date | Event | Actor | Source | Certainty / Notes, oldest first.
- Then: Key dates and deadlines; Conflicts; Gaps and missing documents.
- If the user will keep or share it, make a Sheet (sortable) or a doc.
- Neutral wording: report what each document says ("X's letter states..."), not who is right.

## Self-check
- Every row has a source. Spot-check at least five rows plus every conflict against the original.
- Sorting is correct after normalization; no ambiguous date shown as certain.