---
name: "code-review"
description: "Use when reviewing a pull request, diff or codebase for bugs, security, performance, design and test gaps, and producing severity-ranked, actionable findings."
---

# Code Review

Adapted from Awesome Grok Skills' "Code Review Team" agent (MIT). Review from several specialist angles, then merge into one prioritised report.

## 1. Prepare
- Establish scope: a PR/diff (`git diff main...HEAD`, `gh pr diff <n>`) or a whole codebase.
- Read the PR description/linked issue to learn intent. Review against what the change is *supposed* to do.
- Note language, framework and any project rules (lint config, CONTRIBUTING, CLAUDE.md).
- Run the project's own automated checks if available — lint, typecheck, tests, dependency audit (`npm audit`, `pip-audit`, `cargo audit`) — and use real output rather than guessing.

## 2. Analyse from each angle
For large reviews, these passes can run in parallel subagents; otherwise do them sequentially.

**Correctness** — logic errors, off-by-one, null/undefined handling, race conditions, error paths, broken edge cases, behaviour that contradicts the stated intent.

**Security** — input validation; SQL/command injection (string-built queries); XSS (`innerHTML`, `dangerouslySetInnerHTML`, unescaped templates); CSRF; authn/authz gaps (missing ownership checks); hardcoded secrets; weak crypto (MD5/SHA-1 for passwords); path traversal; unsafe deserialisation; vulnerable dependencies.

**Performance** — accidental O(n²) on large inputs, N+1 queries, missing indexes, unbatched network calls, allocations in hot loops, unclosed resources, unnecessary re-renders, bundle-size bloat.

**Design & maintainability** — single responsibility, coupling, duplication, naming, leaky abstractions, consistency with existing patterns, function/file size, nesting depth.

**Tests** — are new behaviours and edge cases tested? Do tests assert behaviour or just mirror implementation? Over-mocking?

**Context-specific** — frontend: accessibility, responsiveness. Backend/API: consistent error format, rate limiting, logging, docs. Database: migrations reversible, indexes, connection pooling. Deployment: config, health checks, rollback.

## 3. Verify
Pattern matches are leads, not findings. For each candidate issue, read the surrounding code and confirm it is real and reachable. Drop false positives. Construct a concrete failure scenario (inputs/state → wrong result) for anything rated Critical or Important.

## 4. Report
Rank by severity:
- **Critical** — security holes, data loss, crashes, incorrect results on normal paths.
- **Important** — bugs on edge paths, significant performance problems, missing tests for risky logic.
- **Minor/Nit** — style, naming, small cleanups.

For each finding give: file:line, what's wrong, the failure scenario, and a specific fix (code snippet where helpful). Group cross-cutting concerns once instead of repeating them. Briefly note what is done well when it's genuinely notable. End with a clear verdict: approve, approve with minor changes, or changes required.

If a ReportFindings tool or a project review format is specified, use that instead of free-form output.

## Tone
Direct and specific. Phrase suggestions as actions ("extract X into a function", "validate `email` before the query"). Don't pad with praise or hedge real problems.