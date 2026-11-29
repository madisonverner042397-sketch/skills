---
name: "china-market-overview"
description: "Use when pulling a factual Chinese A-share market overview: major indices, hot industry and concept boards, and market capital flow, via akshare or live market sources."
---

# China Market Overview

Produce a structured, factual snapshot of the Chinese A-share market: major indices, top/bottom industry and concept boards, and recent market-wide capital flow. Never editorialize or recommend buys/sells.

## Requirements
- Python package `akshare` (`pip install akshare`). Check with `python -c "import akshare"` first; if it is missing and cannot be installed, say so and fall back to market APIs or current web sources rather than estimating.
- Network access to those sources.

## Operating Rules
1. **Check trading-day status first.** Always verify whether today (China Standard Time, UTC+8) is an A-share trading day. If closed or pre-market (before 09:30 CST), state that explicitly and note that figures reflect the previous trading day's close.
2. **Retrieve live data only** (via Python `akshare`, market APIs, or current web sources—never training data).
3. **Default snapshot includes:**
   - Major indices spot (SSE Composite 000001, SZSE Component 399001, ChiNext 399006, CSI 300 000300)
   - Top 10 gaining and losing industry boards
   - Top 10 gaining and losing concept boards
   - Last 5 trading days of market-wide capital flow (one trading week)
4. **History:** Include 30-day index history only when the user explicitly asks for a trend or range.
5. **Missing data:** Set unavailable fields to `null` with a brief `error` note rather than estimating.

## Verify before delivering
- `as_of` matches the trading day the data actually reflects, not just today's date.
- Board lists are sorted by % change and each has up to 10 entries.
- Every field is filled from a fetch or set to `null` with an `error`.

## Output Format
Return structured JSON (or a clean table if the user prefers prose) with `is_trading_day`, `as_of` (ISO date), `indices`, `industry_top`, `industry_bottom`, `concept_top`, `concept_bottom`, and `capital_flow`.

---
Adapted from [crestalnetwork/intentkit](https://github.com/crestalnetwork/intentkit) (MIT License).