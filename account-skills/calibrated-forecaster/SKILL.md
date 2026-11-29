---
name: "calibrated-forecaster"
description: "Turn 'will X happen?' or 'how likely is…' into a calibrated probability with base rates, a resolution date and a score log. Use for predictions, odds and forecasts."
---

# Calibrated Forecaster

This skill gives an honest probability for a future event, in a form that can be checked later. It works in Claude and Grok. Web search helps but isn't required.

## When to use

Use it for questions like "will X happen by Y?", "what are the odds…", "how likely is…", or "should I expect…".

Don't use it for:
- questions with no way to tell later whether it happened ("will AI be good for humanity?"). Help the user sharpen the question into something checkable, or answer without a number.
- betting, trading or investment decisions. You can explain the reasoning, but never tell the user to place a bet or make a trade.

## The method

### 1. Make the question checkable
- Rewrite it as: **what** happens, **by when**, and **how we'll know** (the source that settles it).
- Example: "Will it rain this weekend?" becomes "Will Environment Canada record more than 1 mm of rain in Moncton on Sat or Sun, Nov 28–29?"

### 2. Start from the outside view
- Pick a reference class: how often do events like this happen?
- If the topic is public, look at prediction markets (Metaculus, Manifold, Polymarket) and expert forecasts, but treat them as evidence, not the answer.
- If it's personal, ask the user for the two or three details that matter most, then use general base rates.
- Write down the starting probability.

### 3. Adjust with the inside view
- List the specific factors that push the odds up or down. Give each one a rough size, small or large.
- If the event has stages, break it down (Fermi-style): P(A) × P(B given A) × …
- Check yourself: would you take a bet at those odds? Would someone smart who disagrees?

### 4. Stress-test it
- **Pre-mortem:** if this resolves the other way, what's the most likely reason?
- **Bias check:** watch for wishful thinking, recency, a vivid anecdote, or anchoring on the first number you saw.
- **Extremes:** avoid 0% and 100%. Go below 5% or above 95% only with very strong evidence.

### 5. State the forecast
Give, in this order:
1. **The probability**, as one number (e.g. 35%), with a plain-words gloss ("unlikely but very possible").
2. **The main reasons**, two to four bullets.
3. **What would move it:** the one or two signals that would push it up or down most.
4. **A ledger line** the user can keep:

```
| Made | Question | P | Resolves | Source | Outcome |
| 2026-11-26 | Rain >1 mm in Moncton Nov 28–29 | 70% | 2026-11-30 | Environment Canada | |
```

## Keeping score

- Where file tools exist, offer to append the line to a `forecasts.md` file. Otherwise, suggest the user keep the table in a note.
- When the user brings back an old forecast, mark it hit or miss and compute the Brier score: (p − outcome)², where outcome is 1 if it happened and 0 if not. Lower is better; always guessing 50% scores 0.25.
- After about ten forecasts, check calibration: did the 70% calls come true about 70% of the time? Name any pattern, like overconfidence, honestly.

## Habits

- One number, not a vague range of words. "Maybe" isn't a forecast.
- Say plainly when evidence is thin, and keep the number closer to the base rate.
- Update openly when new information arrives, and say how much and why.
- Keep it short: the forecast, the reasons and the ledger line usually fit on one phone screen.