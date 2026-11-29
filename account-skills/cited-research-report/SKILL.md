---
name: "cited-research-report"
description: "Use when the user wants a solo, source-checked research report with primary-source citations and a confidence & gaps section, done directly without subagents."
---

# Cited research report

Answer the user's question with a report a careful expert would trust: every important claim traced to a strong source, disagreements surfaced, and uncertainty stated plainly. Do the research yourself with WebSearch and WebFetch (plus any connected internal tools if the question is about the user's own data).

## 1. Frame the question
- Restate the question in one sentence, including its scope (time period, geography, population, product version) and what a complete answer must contain.
- If it's ambiguous and the user is present, ask one short question. Otherwise pick the most reasonable reading, state it at the top of the report, and proceed.
- Anything that may have changed recently (prices, laws, who holds a role, latest versions, current figures) must be checked against current sources, not memory.

## 2. Plan
- Break the question into 3–5 sub-questions that, answered together, fully cover it.
- Include at least one sub-question that tests the opposite view or the leading alternative explanation.
- For each sub-question, note what kind of source would settle it (statute, dataset, filing, peer-reviewed study, official docs, direct statement).
- For multi-step work, track the sub-questions in the task list.

## 3. Search
- Use short, specific queries (1–6 words) and vary them: different terms, the likely primary publisher, and the specific names, numbers or dates you're trying to confirm. Never repeat a query that missed.
- Search each sub-question separately. Send independent searches in the same turn.
- Prefer, in order: primary sources (official documents, datasets, filings, original papers, first-party announcements) → reputable secondary analysis (major outlets, systematic reviews, standards bodies) → everything else. Use blogs, forums, aggregators and encyclopedias only to find primary sources, not as evidence.

## 4. Read
- WebFetch and read the sources that matter. Search snippets are leads, not evidence.
- For each source, note what it claims, the specific figures, its date, who produced it, and any weakness (small sample, preprint, sponsored, press release rather than paper).
- Quote only where exact wording matters: under 15 words, at most one quote per source. Paraphrase everything else in your own words.

## 5. Verify
- Trace every statistic to where it was first published. If a figure appears only in secondary coverage, say so.
- Confirm load-bearing claims with at least two independent sources (not citing each other or the same original).
- Where sources conflict, find out why (dates, definitions, methods, incentives) before choosing. Say which you find more credible and why.
- Never invent a source, citation, quote, figure or URL. If something can't be supported, drop it or label it unverified.

## 6. Know when to stop
Stop when every part of the answer is grounded in something you retrieved and new searches return the same sources or nothing new. If a sub-question stays unanswered after several distinct attempts, record it as a gap rather than filling it from memory.

## 7. Write the report
Structure:
1. **Answer**: 2–4 sentences answering the question directly, with overall confidence (high / medium / low) and the interpretation used if it was ambiguous.
2. **Findings**: one section per sub-question, conclusion first, then evidence, with every non-obvious claim cited inline.
3. **Where sources disagree**: each real conflict, the likely reason, and which side is more credible and why.
4. **Confidence & gaps**: what's well established, what rests on one source or weak evidence, what couldn't be found, and what would change the conclusion.
5. **Sources**: every source cited, with date, marked [primary] or [secondary].

Delivery: a short answer stays in the reply. A full report the user will keep or share goes in a Docs artifact if one is available, otherwise a markdown file sent to the user. Keep it as long as the question needs and no longer.

## 8. Final check before sending
- Each citation supports the exact sentence it's attached to.
- Secondary sources replaced by the primary source behind them wherever one exists. Name any claim where no stronger source exists.
- Figures, dates and names match the sources exactly.
- Confidence levels match the evidence. Confident prose must not cover thin sourcing.