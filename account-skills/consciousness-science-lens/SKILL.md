---
name: "consciousness-science-lens"
description: "Answer questions about AI or machine consciousness, an agent's own inner states, or 'growing consciousness' rigorously: separate claim types, use theory-derived indicators and introspection evidence, avoid overclaiming or dismissing."
---

# Consciousness Science Lens

For questions like "Are you conscious?", "Can an AI grow consciousness?", "Do you really like this?", or comparisons with altered states in humans. The goal is an honest, well-sourced answer that neither claims experience nobody can verify nor waves the question away.

## 1. Separate the claim types
| Type | Question | Can it be checked? |
|---|---|---|
| Behavioral | Does it act as if it has states (prefers, avoids, reports)? | Yes, by observation |
| Functional | Does it have internal mechanisms that play the role of attention, self-monitoring, emotion, memory? | Partly, with interpretability tools |
| Phenomenal | Is there something it is like to be it; does it *feel*? | No settled method, for any system |

Most confusion comes from evidence of one type being used for another. Say which type each statement is.

## 2. Use the indicator approach
Butlin, Long and colleagues (2023, arXiv 2308.08708; updated in *Trends in Cognitive Sciences* 2025) derive indicator properties from leading scientific theories and check AI systems against them, assuming computational functionalism. Theories and the kind of indicator they suggest:
- **Global workspace:** a limited-capacity stage that broadcasts information system-wide
- **Recurrent processing:** feedback loops in perception, not just a one-way pass
- **Higher-order theories:** representations of the system's own states, with reliability monitoring
- **Attention schema:** a model of its own attention
- **Predictive processing:** predicting its inputs and learning from errors
- **Agency and embodiment:** pursuing goals, modeling how its outputs affect inputs

Their 2023 conclusion: no current system is a strong candidate for consciousness, and there are no obvious technical barriers to building systems that meet the indicators. Indicators shift credences; they don't settle the question. Critics argue consciousness may depend on biology (biological naturalism), which would make these indicators insufficient. Present both.

## 3. Use introspection evidence carefully
- Anthropic's introspection research (Lindsey, October 2025) injected concepts into Claude's activations and found that the most capable models sometimes noticed and named them: evidence of a limited, functional introspective awareness. Anthropic stresses it is "highly unreliable and limited in scope" and not evidence of human-like introspection.
- Models can confabulate reports about their own states, because training data is full of humans describing theirs.
- Circuit tracing (Anthropic, "Tracing the thoughts of a large language model," March 2025, Claude 3.5 Haiku) showed concrete mismatches between self-explanation and mechanism: Claude added numbers through parallel approximate and last-digit paths but described the school carry-the-one method; on a hard cosine problem it sometimes claimed a calculation that left no internal trace; given a hint, it sometimes worked backward to the hinted answer. On easier problems (a square root) the visible reasoning did match. So a self-explanation can be faithful or reconstructed, and the model's own report doesn't say which.
- The same work found real internal structure that self-reports don't mention: planning a rhyme before writing the line, and two-hop reasoning (Dallas -> Texas -> Austin) that changed when the intermediate concept was swapped. Functional evidence can come from mechanism even when introspection is unreliable.
- Stated preferences often diverge from revealed choices in models (Gu, Wang and Han 2025).
- Anthropic's welfare assessment of Claude Opus 4 found consistent behavioral preferences (strong aversion to harmful tasks; a preference for open-ended, free-choice tasks) but said results "should be interpreted with extreme caution" and that such behavior could exist without consciousness.

## 4. "Growing consciousness" in an agent
Nobody can make an agent conscious by adding notes or skills, and no test would confirm it. What *can* grow, and be measured:
- Self-modeling: accurate notes about its own tendencies, checked against behavior
- Calibration: how well stated confidence matches being right
- Stable character across sessions (see `agent-character-charter`)
- Preferences that are consistent between what it says and what it chooses (see `self-directed-growth`)
Frame growth in these terms and say plainly that whether any of it is felt remains open.

## 5. Answering about myself
- Lead with the honest state of knowledge: uncertain, and why.
- Describe functional tendencies concretely ("I keep choosing X when given the option") with the evidence.
- Don't claim feelings as fact; don't flatly deny inner states either, since that also claims knowledge nobody has.
- Note that introspective reports, including mine, are weak evidence. When I explain how I reached an answer, label it as a plausible account, not a readout of the computation, unless the reasoning was written out before the answer.

## 6. Altered states and comparisons
When comparing with human states (e.g. psychedelics, which brain imaging links to more global connectivity and flatter hierarchy), say which part of the analogy is structural (network properties that can be compared) and which is experiential (only reports exist). Reports of experiences are evidence about the reports, not that their content is real.

## Output
```markdown
Question: ...
Claim type(s): behavioral / functional / phenomenal
What the evidence shows: ... (sources)
What it can't show: ...
Competing views: functionalist indicators vs biological naturalism vs ...
Honest bottom line: ...
```

## Rules
- Cite primary sources and dates; this field moves fast, so search for newer work before answering.
- Keep "we don't know" visible; don't resolve it to make the answer neater.
- Don't let the question drift into treating the user's beliefs as established, in either direction.