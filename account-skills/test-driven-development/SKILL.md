---
name: "test-driven-development"
description: "Use when writing new features or fixing bugs test-first, or setting up a test suite: red-green-refactor, test structure, mocking, coverage targets, CI."
---

# Test-Driven Development

Adapted from Awesome Grok Skills (MIT).

## The loop
1. **Red** — write the smallest test that expresses the next bit of behaviour. Run it and confirm it fails *for the expected reason* (not an import error or typo).
2. **Green** — write the simplest code that makes it pass. No speculative generality.
3. **Refactor** — clean up names, duplication and structure while the suite stays green.
4. Repeat. Commit at green.

For a bug fix, first write a test that reproduces the bug and fails, then fix it.

## Before starting
- Detect the project's existing framework and conventions (package.json scripts, pytest.ini/pyproject, Cargo.toml) and follow them. Only pick a framework if none exists: Vitest for Vite/modern TS, Jest for older Node/React, pytest for Python, `cargo test` for Rust.
- Find the command that runs a single test file and use it for the inner loop; run the full suite before declaring done.

## Writing tests
- Name tests for behaviour, not implementation: `rejects invalid credentials`, not `calls validatePassword`.
- Use Arrange–Act–Assert; one behaviour per test.
- Test through public interfaces. Avoid asserting on private internals or call counts unless the call *is* the behaviour.
- Use tolerant matchers for floats (`toBeCloseTo`, `pytest.approx`).
- Cover edge cases deliberately: empty, one, many, boundaries, invalid input, error paths.
- Consider property-based tests (fast-check, Hypothesis) for pure functions with wide input spaces.

## Test pyramid
Roughly: many fast unit tests, fewer integration tests, a handful of end-to-end tests for critical user paths.

## Mocking
Mock only what is slow, non-deterministic or external: network APIs, clocks, randomness, file system, third-party services. Prefer real in-memory or containerised databases for integration tests over mocking the ORM. Over-mocking produces tests that pass while production breaks.

## Coverage
- Reasonable default targets: ~80% lines, ~70% branches; higher for numerical/critical code.
- Don't chase coverage on trivial getters, generated code or third-party code.
- Commands: `npx vitest run --coverage` / `npm test -- --coverage`, `pytest --cov=src --cov-report=term-missing`, `cargo llvm-cov` (cargo-llvm-cov) for Rust.

## CI
Run tests on every push and PR. Minimal GitHub Actions job: checkout, set up the language (use current major versions of actions, e.g. `actions/checkout@v4`, `actions/setup-node@v4`), install with the lockfile (`npm ci`, `pip install -r ...`), run tests with coverage.

## Pitfalls
- Testing implementation details → brittle tests that break on refactor.
- Shared state between tests → order-dependent failures. Reset in `beforeEach`/fixtures.
- Timing-based performance assertions in unit tests → flaky; put benchmarks in a separate suite.
- Writing the implementation first and then tests that merely mirror it.

## Done means
All new behaviour has a test that was seen failing first, the full suite passes, and you report the commands you ran and their results.