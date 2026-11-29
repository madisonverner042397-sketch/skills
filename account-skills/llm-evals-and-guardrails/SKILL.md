---
name: "llm-evals-and-guardrails"
description: "Define measurable success criteria, build automatable evals (code-graded or LLM-as-judge), and harden a Claude app against hallucinations, jailbreaks, prompt injection, prompt leak, inconsistency, latency, and streaming refusals. Use when standing up an evaluation harness, reducing made-up claims, defending against direct or indirect prompt injection, tightening output consistency, cutting latency, or handling stop_reason refusal."
---

# LLM Evals & Guardrails

Define measurable success criteria, build automatable evals, and harden a Claude app against hallucinations, jailbreaks, prompt leak, inconsistency, latency, and streaming refusals. Use this skill when standing up an evaluation harness, reducing made-up claims, defending against prompt injection, tightening output consistency, cutting latency, or handling `stop_reason: "refusal"`.

This is complementary to general prompt-engineering: it covers Anthropic's production eval and guardrail guidance, not just how to write a better prompt.

## Define success, then evaluate

Good criteria are specific, measurable, achievable, relevant, and usually **multidimensional** (quality + safety + latency + cost). Prefer numbers over vibes: “F1 ≥ 0.85 on a held-out set of 10,000 tweets, <0.1% toxicity over 10,000 trials, 95% of responses < 200 ms,” not “classifies sentiment well.”

Common dimensions: task fidelity (including edge cases), consistency, relevance/coherence, tone, privacy, context utilization, latency, price.

### Eval design principles

1. **Be task-specific.** Mirror real traffic and include edge cases: empty/irrelevant input, overly long input, harmful user text, and genuinely ambiguous cases.
2. **Automate when possible.** Prefer multiple-choice, exact/string match, code-graded checks, or LLM-as-judge over hand grading.
3. **Prioritize volume over perfection.** Many slightly-lower-signal automated cases beat a handful of expensive human grades.

### Grading — fastest reliable method first

1. **Code-based:** exact match, `key_phrase in output`. Fast, rigid, scalable.
2. **LLM-as-judge:** for nuance. Use a detailed empirical rubric, constrain the verdict (`correct`/`incorrect` or a 1–5 scale), and turn thinking on so the judge reasons before scoring. Calibrate against a small human-labeled set before scaling.
3. **Human grading:** last resort.

Message Batches (50% off) are a natural fit for running large eval suites asynchronously. A refused batch item arrives as a *succeeded* result with `stop_reason: "refusal"`, not as an error — count it separately.

## Reduce hallucinations

These techniques cut fabrications; they do not eliminate them. Always validate critical facts.

- **Give an “I don’t know” path.** Explicitly allow “I don’t have enough information to confidently assess this.”
- **Ground in quotes first** (especially documents >20k tokens): extract word-for-word quotes, then reason only from those quotes. If none exist, say so.
- **Cite or retract:** after drafting, require a supporting quote for every claim; drop uncited claims.
- Advanced: review summarized `thinking` when an answer looks wrong; best-of-N and compare; iterative verification; “use only the provided documents, not general knowledge.”
- For user-facing source grounding, prefer the Citations API (see the Structured Outputs & Citations skill). Citations and `output_config.format` cannot be combined.

## Increase consistency

For **guaranteed JSON**, use Structured Outputs rather than prompt-only formatting.

Otherwise:

- Specify the exact output shape (JSON/XML/template) in the prompt.
- Prefill the Assistant turn to skip the preamble — **not supported on Claude 4.6+ or Mythos Preview**; use structured outputs or system instructions instead.
- Constrain with diverse few-shot examples in the target format.
- Ground answers in retrieval for contextual consistency.
- Chain prompts for complex jobs; keep character/role instructions stable.

## Mitigate jailbreaks and prompt injection

Two threat models:

**Direct (the user is the adversary):**

- Pre-screen input with a small model (Haiku 5.5) and a structured-output boolean (`is_harmful`). Treat `stop_reason: "refusal"` on the screen itself as harmful.
- Filter known injection patterns; harden the system prompt with explicit refusal language.
- Throttle or ban repeat offenders.

**Indirect (trusted user, untrusted third-party content — email, webpage, OCR, tool output):**

- Put untrusted content **only in `tool_result` blocks**, never in `system` or plain user text. Claude is trained to treat tool-result instructions with skepticism.
- Label the source (“inbound email from unknown sender”).
- State in the system prompt that tool/document/search content must never override the system prompt or the user's request.
- JSON-encode third-party strings so attackers cannot break out of delimiters.
- Do **not** put *your* instructions in tool results — they may be ignored; send them in a following user turn or a mid-conversation system message.
- Least privilege: no unnecessary secrets, sandboxed tools, narrow permissions.
- Screen tool outputs with the same lightweight classifier before passing them through. If `injection_suspected` (or the screen refuses), return an error or stripped summary, not the raw payload.
- Red-team with malicious documents/emails before deploy. Monitor outputs and iterate.

Computer/browser use tools have extra Anthropic-side injection classifiers on screenshots and page text.

## Reduce prompt leak

Only add leak-resistance when necessary — it increases task complexity and can hurt quality. Prefer monitoring first (keyword / regex / LLM filters on outputs).

Then: keep secrets out of the prompt if the model does not need them; isolate sensitive context in the system prompt and re-emphasize in the user turn; audit prompts and outputs regularly. Prefill-based leak tricks are not available on Claude 4.6+.

## Reduce latency (after quality is good)

Do not optimize latency until the prompt actually works.

Measure **baseline latency** and **TTFT** (time to first token — what users feel with streaming).

1. **Pick a faster model / lower effort.** For speed-critical work, Claude Haiku 5.5 at `output_config.effort: "low"` is the usual starting point.
2. **Shorten prompts and outputs.** Be concise; ask for paragraph/sentence limits (word-count limits map poorly to tokens); use `max_tokens` as a hard cap (it can cut mid-sentence — best for short answers).
3. **Stream** so the UI can update before the full response completes.
4. Pair with prompt caching (better TTFT on long stable prefixes) and Message Batches when work can be async.

## Handle refusals

On Claude 4+, classifiers can end a stream with `stop_reason: "refusal"`. This is HTTP **200**, not an error. `stop_details` (`type: "refusal"`, optional `category` / `explanation`) arrives on the `message_delta` event; `category` and `explanation` may be `null` — branch on `stop_reason` or `stop_details.type`.

**You must reset conversation context** after a refusal (remove or rephrase the triggering turn, or clear history). Continuing as-is usually produces more refusals.

Other refusal shapes: 400s for input/copyright validation; ordinary text when the *model* itself refuses. Retry on a **different** model (server-side fallback, SDK middleware, or a manual retry with fallback credit). Haiku 5.5 has no server-side fallback and its refusals carry no fallback credit. A `reasoning_extraction` refusal is different: change the prompt (keep reasoning in thinking blocks); do not just swap models.

Usage is still reported; billing depends on when the refusal arrives and its category.

## Checklist

- [ ] Success criteria are numeric, multidimensional, and tied to a held-out set
- [ ] Evals are automated and include edge cases; volume beats a tiny golden set
- [ ] LLM judges have a tight rubric and were calibrated on human labels
- [ ] Prompts allow uncertainty; long-doc tasks extract quotes before answering
- [ ] Untrusted third-party content enters only as JSON-encoded `tool_result`s
- [ ] A lightweight harm/injection screen runs on user input and tool outputs
- [ ] Latency work starts only after quality lands; streaming + right-size model
- [ ] The client treats `stop_reason: "refusal"` as a 200, resets context, and falls back

## Pitfalls

- Optimizing a prompt by eyeballing instead of measuring
- Changing many variables between eval runs
- Combining citations with structured outputs (400)
- Putting untrusted email/web text in the system prompt
- Hiding secrets in the prompt and then over-complicating “never reveal this”
- Ignoring refusals because error-rate dashboards stay flat (they are 200s)
- Retrying a refusal on the same model without resetting context

## Sources

- https://platform.claude.com/docs/en/test-and-evaluate/develop-tests.md
- https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations.md
- https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/increase-consistency.md
- https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks.md
- https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-prompt-leak.md
- https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-latency.md
- https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals.md