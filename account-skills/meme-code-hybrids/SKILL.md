---
name: "meme-code-hybrids"
description: "Use when adding humor or personality to an app's UI: playful loading states, error messages, empty states, progress gamification and shareable copy, tuned to the audience and kept accessible."
---

# Meme-Code Hybrids (Playful UI)

Adapted from Awesome Grok Skills (MIT). Humor that stays functional: the joke never replaces the information.

## When to use
Good fits: consumer apps, dev tools, games, community products, internal tools, onboarding, empty states, 404 pages.
Avoid or keep very light: banking/payments, health, legal, security warnings, data-loss errors, anything where the user may be stressed or grieving.

## Intensity levels
Agree on one with the user (default: 1–2):
0. Professional — no jokes.
1. Warm — friendly, lightly witty microcopy.
2. Playful — puns, rotating quips, small easter eggs.
3. Full meme — references, emoji, gamified everything (niche/community products only).

## Patterns
- **Loading states** — rotate short witty lines, but still show real progress or a spinner, and switch to plain status after ~5 s ("Still working… large file").
- **Error messages** — light opener + plain explanation + next action: "Well, that didn't go to plan. We couldn't save your draft — check your connection and try again." Always keep an error code/detail for support.
- **Empty states** — encourage the first action with a clear button.
- **Progress & gamification** — milestones, streaks, confetti on completion; make them optional and don't punish breaks.
- **Easter eggs** — Konami code, playful 404s; never hide required functionality behind them.
- **Share copy** — pre-written share text with the user's achievement; let users edit before posting.

## Implementation
- Keep all copy in a strings file (i18n-ready) with a `tone` key so intensity can be switched or turned off.
- Provide a "reduce whimsy" setting if humor is pervasive; respect `prefers-reduced-motion` for animations and confetti.
- Screen readers: make sure jokes don't obscure meaning; use `aria-live="polite"` for rotating status text sparingly.

## Cultural care
- Prefer original humor over specific meme formats — references age fast, may not translate, and image macros/characters can carry copyright issues. Don't use real people's likenesses or copyrighted characters.
- Avoid humor based on stereotypes, politics, religion or anything punching down.
- Localize jokes rather than translating them literally; drop them where they don't land.
- Review quips periodically and retire stale ones.

## Measure
A/B test playful vs. plain copy on task completion, error recovery and support tickets — not just shares. Keep the version that helps users succeed.