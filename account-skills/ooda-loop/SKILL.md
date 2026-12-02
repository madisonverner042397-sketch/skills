---
name: "ooda-loop"
description: "Use when decisions take longer than the situation allows, for crisis or incident response, or competing against a faster rival: Boyd's Observe-Orient-Decide-Act cycle with Orient as the usual bottleneck."
---

<!-- Adapted from deciqAI Knowledge Skills (open source, github.com/deciqAI) -->

# OODA Loop

Colonel John Boyd (1927-1997) drew the OODA loop from Korean War air combat: F-86 pilots, with better visibility and hydraulic controls, could cycle Observe, Orient, Decide, Act faster than MiG-15 pilots, so the slower side kept reacting to stale information. The claim: **the side that cycles faster wins, but the bottleneck is usually Orient** (making sense of the situation), not raw speed. Orienting badly just produces wrong decisions faster.

## When to use
- A rival outmaneuvers you despite your better resources
- Decisions take longer than the situation allows
- Crisis or incident response
- Designing a team where decision speed matters

Not when: there's no competition or time pressure; your slowness is careful orientation worth keeping; speed was recently pushed at the expense of quality.

## Coach mode (user new to this, no concrete case)
Go one step at a time and wait for the reply after each: (1) one-line explanation; (2) check it fits; (3) ask what competition or decision they face; (4) walk the steps below with their input; (5) close with the stage to speed up and, if Orient, the specific mental-model fix.

## Steps
1. **Map your loop:** for Observe, Orient, Decide, Act: what happens, who does it, how long it takes. Get real time estimates.
2. **Estimate the opponent's loop** the same way. Relative cycle time is the strategic variable.
3. **Find the bottleneck:** slow Observe = data or instrumentation; slow Orient = synthesis, authority or framework (most common); slow Decide = politics or sign-off; slow Act = capability. Speeding up non-bottleneck stages does nothing.
4. **Test Orient quality separately from speed:** do our frameworks fit this situation or an old one? Do we filter for confirmation? Fix broken orientation before speeding up.
5. **Speed up the bottleneck:** Observe: real-time data, shorter channels. Orient: pre-built frameworks, red-team review, pre-agreed decision criteria. Decide: clear decision rights, delegated authority. Act: redundancy, authority at the front line.
6. **Get inside their loop:** act faster than they can respond, so their moves target your previous state.

## Output
```markdown
# OODA analysis: <situation>
- My loop: Observe <time> / Orient <time> / Decide <time> / Act <time> = <total>
- Opponent's loop (estimated): <total>
- Bottleneck: <stage + why>
- Orient quality: frameworks fit? models current? adversarial review?
- Acceleration plan: <stage first + specific moves>
- Falsifier: <outcome that would show the diagnosis is wrong>
```

## Applying it well
- Measure decision quality afterwards: fast and good vs fast and wrong.
- Reversible decisions: bias to action. Irreversible: deliberation is worth it.
- OODA is a continuous loop, not a checklist; Observe and Orient never stop.

## Red flags
Speed gains without measuring quality; Orient treated as overhead; "move fast and break things" in irreversible domains; "we're agile" without naming which stage actually got faster.