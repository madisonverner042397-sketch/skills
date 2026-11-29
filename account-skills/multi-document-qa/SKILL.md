---
name: "multi-document-qa"
description: "Answer questions across a set of documents (uploads, a Drive folder, a zip) with pinpoint citations, conflicts flagged, and gaps stated plainly. Use for folder Q&A or document review."
---

# Multi-document Q&A

Goal: answers a reader can check in under a minute per claim.

## 1. Build the set
- List every document in scope: name, type, date, page count. Ask only if scope is unclear and it matters (for example, "the contracts" when the folder holds drafts and finals).
- Read each file fully with the right tool (pdf-reading, file-reading, Drive read_file_content). OCR scanned PDFs first. Never answer from file names.
- Spot near-duplicates and versions (same title, small diffs, "v2", "redline", "executed"). Treat the latest executed or final version as controlling unless the user says otherwise, and say which one you used.
- Large sets (over ~30 documents or ~300 pages): write an index file (doc id, title, date, version, one-line summary, key defined terms) and work from it. Reread the source for every quoted claim.

## 2. Retrieve before answering
- Restate the question as what would count as an answer (a figure, a party, a clause, yes/no).
- Search every document for the concept, not just the keyword: synonyms, defined terms (check the definitions section), cross-references, schedules, annexes, amendments.
- Collect candidate passages with doc id, page or section, and an exact short quote.

## 3. Answer
- Lead with the answer. Follow each claim with [Doc title, p. X / s. Y].
- Quote only the operative words (under ~25 words); paraphrase the rest.
- Conflicts: if documents disagree, show both with cites and say which likely controls and why (later date, executed over draft, order-of-precedence clause, amendment).
- Gaps: if the set does not answer it, say "Not found in the N documents reviewed" and list what you searched for. Anything from general knowledge is labeled as outside the documents.
- Keep what the documents say separate from your interpretation.

## 4. Self-check before sending
- Reopen each cited location and confirm quote and page.
- Confirm every document in scope was searched; name any that could not be read.
- For legal, medical or financial material, note once that this is document analysis, not professional advice.

## Output
- One question: short answer, cited support, conflicts and gaps.
- Many questions or a full review: Question | Answer | Source | Confidence | Notes, as a Sheet or doc if the user will keep it.