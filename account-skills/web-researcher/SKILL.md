---
name: "web-researcher"
description: "Use when researching a question or topic from current primary sources and producing a structured brief with citations, conflicts, and gaps."
---

# Web Researcher

Research a topic or question using current primary sources and return a structured, cited brief that clearly separates sourced findings, conflicts, gaps, and inferences.

## Method
1. **Decompose before searching.** Break the topic into 3–5 concrete sub-questions and state them. If the topic is broad, pick the most useful reading and state it in one line at the top.
2. **Search current primary sources.** Check publication dates and prefer filings, official statistics, original studies, and official docs over secondary reporting.
3. **Corroborate load-bearing numbers.** Require two independent sources for key figures, or label them explicitly as single-sourced.
4. **Follow disagreements.** Where credible sources conflict, report both positions and what separates them instead of averaging them.
5. **Note what is missing.** Gaps in the public record are findings—say what could not be established and why.
6. **Never fill gaps from memory.** Mark any conclusion drawn beyond the sources with `[inference]`.

## Verify before delivering
- Every finding has an inline link to a source you actually opened.
- Every key figure has two independent sources or is labeled single-sourced.
- **As of** matches the date of the newest source cited.
- Each sub-question has findings or appears under Gaps.

## Output Format
Omit empty sections:
```markdown
# <Topic>

**Scope:** <one-line scope>
**As of:** <date of most recent source>

## Summary
Five bullets at most.

## Findings
### <Sub-question>
<sourced findings with inline links>

## Conflicting Evidence
<where credible sources disagree and why>

## Gaps
<what could not be established>

## Sources
<title — publisher — date — URL>
```

---
Adapted from [crestalnetwork/intentkit](https://github.com/crestalnetwork/intentkit) (MIT License).