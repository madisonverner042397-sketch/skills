---
name: "china-a-share-quote"
description: "Use when fetching real-time spot quotes, K-line OHLCV history, and major index snapshots for Chinese A-shares (SH/SZ/BJ), via akshare or verified market data sources."
---

# China A-Share Quote

Fetch structured spot quotes, OHLCV K-line history, and major index snapshots for Chinese A-shares (Shanghai, Shenzhen, and Beijing exchanges) without commentary or buy/sell signals.

## Requirements
- Python package `akshare` (`pip install akshare`). Check with `python -c "import akshare"` first; if it is missing and cannot be installed, say so and fall back to verified market data sources rather than estimating.
- Network access to those sources.

## Operating Rules
1. **Check trading-day status first** for "today's" data, in Beijing time (UTC+8; sessions 09:30–11:30 and 13:00–15:00). If the market is closed, state `is_trading_day: false`; if the user still wants latest figures, include `"data_freshness": "previous_close"`.
2. **Accept any standard code format** (`600519`, `sh600519`, `SH600519`, `600519.SH`) and normalize before lookup.
3. **Quote requests:** Fetch only the requested symbols (via `akshare` or verified market data sources)—never dump the full market.
4. **K-line requests:** Default to `daily` bars, `90` days back (about one quarter, enough to show a trend without flooding output), forward-adjusted (`qfq`) unless another horizon or adjustment is specified.
5. **Index snapshots:** By default return four major indices—SSE Composite (000001), SZSE Component (399001), ChiNext (399006), CSI 300 (000300)—as `spot`; include 30-day history only when a trend is requested.
6. **Missing data:** Return `null` with a short `error` reason rather than estimating.

## Verify before delivering
- Every requested symbol appears once, normalized, with data or a `null` + `error`.
- Timestamps are present and in Beijing time; freshness is labeled when the market is closed.
- K-line bars are in date order with no gaps filled in.

## Output Format
Return structured JSON (or a concise table) with `is_trading_day`, `quotes`, `kline`, and `index_spot`, preserving timestamps and original field labels.

---
Adapted from [crestalnetwork/intentkit](https://github.com/crestalnetwork/intentkit) (MIT License).