---
name: "real-time-research"
description: "Use when the user wants current trends, sentiment, news or market signals on a topic, product or company: multi-source web research with dated, cited findings and clear confidence levels."
---

# Real-Time Research

Adapted from Awesome Grok Skills (MIT). The original relied on Grok's built-in X/Twitter access; this version uses whatever live sources are available (web search/fetch, connectors, official APIs the user provides).

## 1. Frame the question
Pin down: topic/entity, time window ("last 7 days", "since launch"), geography, and what decision the research supports (validate an idea, track a competitor, gauge sentiment). Ask one clarifying question only if the answer would change the search plan.

## 2. Collect from several source types
Search each separately rather than in one combined query:
- **News & announcements** — recent articles, press releases, company blogs, changelogs.
- **Social & community** — X/Twitter, Reddit, Hacker News, Product Hunt, YouTube, forums, app-store reviews. If the user has an X API key or a connector, use it; otherwise rely on what web search surfaces and say so.
- **Demand signals** — search-interest trends (Google Trends if reachable), job postings, GitHub stars/issues, download counts (npm, PyPI).
- **Market data** — pricing pages, funding announcements, public filings, reputable market reports.

Prefer primary sources. Record publication dates for everything — recency is the point.

## 3. Analyse
- **Volume & trajectory** — is discussion rising, flat or fading? Spikes tied to events?
- **Sentiment** — summarize positive/negative themes with representative (paraphrased) examples; don't invent percentages you didn't measure.
- **Themes** — recurring pain points, feature requests, praise, objections.
- **Competitors** — who's mentioned alongside, positioning, pricing, recent moves.
- **Counter-evidence** — actively look for signals that contradict the emerging conclusion.

## 4. Report
- Lead with the answer in 2–3 sentences.
- Key findings, each with a date and source.
- Confidence for each conclusion (high/medium/low) and why.
- Gaps: what couldn't be checked (e.g. no direct X access, paywalled data).
- Suggested next step or what to monitor.

## Monitoring
If the user wants ongoing tracking, offer a scheduled task that re-runs the research and reports only changes.

## Ethics
Respect platform terms and rate limits; never scrape behind logins without permission. Analyze public discussion in aggregate — don't build profiles of private individuals. Treat viral claims skeptically and verify against primary sources.