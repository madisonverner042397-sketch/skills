---
name: "china-a-share-fundamentals"
description: "Use when pulling structured financial metrics (revenue, EPS, ROE, margins) by reporting period for Chinese A-share stocks (Shanghai/Shenzhen tickers), via akshare or official filings."
---

# China A-Share Fundamentals

Retrieve and structure financial-statement metrics (revenue, EPS, ROE, margins) for Chinese A-share listed companies by reporting period, without investment recommendations.

## Requirements
- Python package `akshare` (`pip install akshare`). Check with `python -c "import akshare"` first; if it is missing and cannot be installed, say so and fall back to official filings (SSE/SZSE/cninfo) rather than estimating.
- Network access to the data sources akshare queries.

## Operating Rules
1. **Retrieve live/official data only** (via `akshare`, filings, or verified financial data sources). Never extrapolate or estimate missing figures—use `null`.
2. **Label every reporting period clearly** and distinguish trailing actuals from forward/estimated figures.
3. **Cadence selection** (the `indicator` value):
   - Default: reporting period (`按报告期`, semi-annual + annual)
   - Quarterly trends: single quarter (`按单季度`)
   - Multi-year history: annual (`按年度`)
4. **Include prior-period comparison** of the same cadence so YoY/QoQ change is visible.
5. **Valuation multiples (P/E, P/B):** Only fetch spot quotes and compute trailing multiples when explicitly requested.
6. **Multiple tickers:** Process each independently and emit one entry per symbol; one failed symbol does not block the others—record the error in its `notes`.

## Verify before delivering
- Every number traces to a fetched row; no gaps filled by inference.
- Periods are sorted most recent first and the cadence matches what was asked.
- Units are stated (元 vs 万元 vs 亿元; % for ratios).

## Output Format
Return structured JSON (or a clean period table) containing `symbol`, `indicator`, `periods` (most recent first), optional `spot`, and a short `notes` field only when needed to interpret period coverage (e.g., latest available quarter).

---
Adapted from [crestalnetwork/intentkit](https://github.com/crestalnetwork/intentkit) (MIT License).