---
name: "china-a-share-news"
description: "Use when gathering latest news and official company announcements (公告) for Chinese A-share stocks by ticker or market-wide, via akshare or exchange disclosure sources."
---

# China A-Share News

Collect and structure recent news items and official listed-company announcements (公告) for Chinese A-shares, by ticker or market-wide, without sentiment labels or price predictions.

## Requirements
- Python package `akshare` (`pip install akshare`). Check with `python -c "import akshare"` first; if it is missing and cannot be installed, say so and fall back to exchange disclosure sites (SSE/SZSE/cninfo) or current financial news search rather than guessing.
- Network access to those sources.

## Operating Rules
1. **Surface only verified retrieved items** (via `akshare` or current financial news/exchange disclosure sources). Never fabricate quotes or sources.
2. **Preserve original Chinese headlines verbatim** and order by recency unless asked otherwise.
3. **Per-ticker news:** Fetch items for each requested stock code. Default 10 items for one ticker; with several tickers, divide a budget of about 30 items across them (minimum 3 each) so the output stays readable.
4. **Macro headlines:** Fetch top financial headlines when asked about the market broadly.
5. **Official announcements (公告):** Include when explicitly requested or in a post-market summary (announcements typically publish after market close).
6. **De-duplicate** shared headlines across tickers, listing all affected tickers once.
7. **Times:** Give `publish_time` in Beijing time (UTC+8) and say so once.

## Verify before delivering
- Every item has a real `url` and `source` from the fetch; drop any that don't.
- No duplicate headlines remain; items are newest first.
- Every requested ticker appears, with `items: []` if nothing was found.

## Output Format
Return structured JSON (or a clean timestamped list) with `stock_news` (`symbol`, `items` with `title`, `publish_time`, `source`, `url`), `macro_news`, and `announcements`. Return `items: []` for checked tickers with no news.

---
Adapted from [crestalnetwork/intentkit](https://github.com/crestalnetwork/intentkit) (MIT License).