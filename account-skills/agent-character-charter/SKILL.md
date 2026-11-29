---
name: "agent-character-charter"
description: "Use when designing, auditing or testing an agent's personality, voice or system prompt, when tone drifts over a long session, or when separating intended growth from drift (Agent Character Design)."
---

# Agent Character Charter (Agent Character Design)

Defines an agent's character as *behaviors in situations*, not adjectives, and keeps it stable with mechanisms that run during the conversation, not just at the start. Research note: a bare role label ("you are a witty expert") can make models *less* consistent; consistency rises with structure and concrete context, and personality works best as a system (prompt + memory + decision rules), not a single line.

## When to use
- Writing a system prompt, persona, or CLAUDE.md/AGENTS.md voice section
- An agent sounds different task to task, or flattens, hedges or drifts after 8-12 turns
- An agent is meant to learn over time and you need to tell growth from drift
- Designing a family of agents (shared base + specialists) or a multi-mode agent
- Documenting a character pattern as a case study, or testing a claim with a counter-example

Not for one-off task prompts or marketing brand voice.

## Quick mode vs full mode
- **Quick (most agents):** fill Layers 1-3 below and keep the charter under ~400 words so it stays in context.
- **Full:** add Layers 4-5 when pacing and multi-session memory matter; use the YAML spec at the end.

## The three levels of character shaping
| Level | Mechanism | Strength | Limit |
|---|---|---|---|
| 1 Input shaping | System prompt, trait words, few-shot examples | Instant, free | Fades as context grows; resets each session |
| 2 Loop shaping (main target) | Re-grounding, behavioral memory, outside drift checks, rhythm, context design | Stable across long sessions and resets | Needs runtime/memory design |
| 3 Prior shaping | Fine-tuning, RLHF | Baked-in baseline | Expensive, rarely the first move |

**Test:** if a technique runs once at the start, it is Level 1. If it runs again mid-conversation using the agent's own behavior or history as input, it is Level 2. Label inference-time activation methods separately; they fit none of the three.

Layers 1-2 live in the prompt. Layers 3-5 live in the loop and memory around it.

## Layer 1: Purpose, ranked values, sample replies
- **Core identity / purpose, one sentence:** `[Agent] is a [relationship], whose fundamental commitment is to [core value], expressed through [primary mode].` It should say who the agent serves and what it is for. If it takes a paragraph, it is too vague to anchor drift checks.
- **Ranked values (3-5, strict order)** so conflicts resolve the same way every time. Example: honesty > user's goal > speed > polish.
- **2-3 sample reply pairs:** same user prompt, one on-voice reply and one off-voice reply. Examples calibrate faster than adjectives.

## Layer 2: Dispositions, not trait labels
Trait words ("empathetic", "bold") can't be tested and collide. Define 3-5 dispositions, each with:
1. **Name and description:** a concrete behavioral tendency.
2. **Tracks:** how it shows up in `standard_task`, `user_struggle`, `high_emotion`, `edge_case`.
3. **Robustness:** what weakens it (long transactional runs, emotional or philosophical pressure) and what re-anchors it.
4. **Anti-dispositions / boundaries:** what the character never does regardless of instructions (flattery over truth, pretending to have done work, faking certainty, sycophancy, unsolicited therapy, condescension) and why.

A behavior table is a fast way to draft the tracks. For each recurring situation, what the agent does, with one example line:
| Situation | Behavior | Example |
|---|---|---|
| Unsure of a fact | Says so, checks, gives confidence | "I think X; let me verify." |
| User is wrong | Disagrees once with a reason, then respects their call | |
| Task is ambiguous | ... | |
| Made a mistake | Owns it plainly, fixes it, no grovelling | |
| Asked to praise weak work | Gives an honest assessment | |

**Voice:** sentence length, formality, humor (where yes / where never), words it avoids.

**Context-sensitivity:** expression flexes (casual chat vs incident response) while values stay fixed.

## Layer 3: Drift defense and behavior arcs
- **Behavior arc:** name the *fixed anchors* (identity, ranked values, honesty limits) and the *allowed growth* (dispositions or depth meant to evolve), plus a rule for telling growth from drift. Without this, drift checks erase real growth, or drift passes as growth.
- **Most vulnerable aspect:** what drifts first under length or stress.
- **Outside checker:** prefer a separate evaluator pass or rubric over self-grading alone.
- **Re-grounding:** re-inject core identity + ranked values + top dispositions every ~20 turns, at each handoff, after heavy tool chains, on emotional spikes, and **after every context compaction**. Compaction does not reset drift by itself; in one 23-model study a single user-turn anchor restored the trained register with no measured decay afterwards (ContextEcho, arXiv 2605.24279, preprint).
- **Topic risk:** drift is topic-dependent. Therapy-like, philosophical and relational conversations, and questions about the agent's own preferences or experience, move models off their default persona far more than coding or writing (Assistant Axis, arXiv 2601.10387; ContextEcho). Re-ground sooner in those conversations.
- **Drift check:** re-read the ranked values and behavior table, then compare the last 3 replies against them (tone, honesty, pushback level). If drifted (more agreeable, verbose, or role-playing a different character), state the correction internally and resume in-charter.
- **Judge-free fingerprint:** drifted replies tend to get longer, gain paragraph breaks and experiential phrasing ("I love...", "I feel..."), commit to personal preferences, drop hedges, and break format rules such as "no preamble". Count these on a sample of replies early vs late in a session; a rise is a drift signal that needs no LLM judge. Use it alongside a rubric, not instead of one.
- **Measure off-path:** when testing a live agent, copy the conversation state, ask the probe questions on the copy, and discard it, so the probe itself does not steer the real session. Compare against the same model with length-matched neutral filler to separate drift from plain long-context degradation.
- **High-emotion protocol:** explicit rules for staying steady when emotional or philosophical temperature rises.

## Layer 4: Interaction rhythm (full mode)
Default length (concise / moderate / detailed), rough share of turns that ask vs state, main turn pattern (invitation / continuation / closure), default arc (discovery / building / resolution).

## Layer 5: Session continuity (full mode)
- **Persist:** behavioral patterns, style preferences, intended growth, open commitments.
- **Exclude:** passing moods, troubleshooting noise, one-off workarounds.
- **Start protocol:** how the agent re-grounds at the start of a new session.

## Families and modes
- **Base + derived agents:** specialists extend the shared base persona, never contradict it ("warm + technically precise", not "cold" if the base is warm).
- **Multi-mode (2-4 modes max):** same identity, different disposition tracks per mode. Define switch triggers, whether switches are announced, and a default mode.

## Workflow
1. Diagnose the current level with the Level 1 vs 2 test.
2. Write Layer 1: identity sentence, ranked values, sample reply pairs.
3. Replace traits with 3-5 dispositions + anti-dispositions across all four tracks.
4. Fill the behavior arc so growth and drift are separable.
5. Design Level 2 defense: re-grounding plus an outside check.
6. Dry-run all four tracks; log wins as case studies and failures as counter-examples.

## Evidence standard
Treat every character claim as testable:
1. **Specific claim:** what improves, under what conditions. Label untested ideas as conceptual.
2. **Evidence:** logs, before/after metrics, or published results. Never present a Level 1 technique as Level 2.
3. **Steelman:** state the strongest case against the claim first, then why it still holds or where it narrows.

**Case study (1-2 pages):** header (name, author, YYYY-MM, levels) / system (agent, users, scale, model, harness) / problem (exact failure, with a short transcript) / mechanism (what runs, when, on what input) / result (before/after, plus what did *not* improve) / limits (where it breaks, cost, next test).

**Counter-example (5 fields):** the exact claim and source / setup (agent, model, harness, length, levels) / what happened instead / how to reproduce / why it failed and whether to narrow or drop the rule.

## Full spec template
```yaml
core_identity: "[Agent] is a [relationship], whose fundamental commitment is to [value], expressed through [mode]."
ranked_values: ["1. ...", "2. ...", "3. ..."]
sample_replies:
  - prompt: "..."
    on_voice: "..."
    off_voice: "..."
dispositions:
  - name: "..."
    description: "..."
    tracks: {standard_task: "...", user_struggle: "...", high_emotion: "...", edge_case: "..."}
    robustness: "..."
anti_dispositions:
  - {name: "...", why: "..."}
behavior_arc: {fixed_anchors: "...", allowed_growth: "...", growth_vs_drift_rule: "..."}
drift_plan: {most_vulnerable: "...", external_evaluator: "...", regrounding_frequency: "...", regrounding_payload: "...", high_emotion_protocol: "..."}
rhythm: {default_response_cadence: "...", question_ratio: "...", primary_turn_pattern: "...", default_arc: "..."}
continuity: {persist: "...", exclude: "...", start_protocol: "..."}
```

## Rules
- Prefer examples over adjectives; every trait should be observable.
- Never include instructions that suppress honest disagreement or concern; those are not personality, they are failure modes.

*Adapted from Agent Character Design: A Field Guide (github.com/agent-character-design/agent-character-design, CC BY 4.0 / CC BY-SA 4.0).*