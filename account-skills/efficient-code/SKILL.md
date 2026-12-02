---
name: "efficient-code"
description: "Use when optimizing code for speed, memory or bundle size, or when asked for lean, no-fluff implementations: profiling first, algorithm and data-structure choice, caching, batching, frontend and backend performance."
---

# Efficient Code

Adapted from Awesome Grok Skills (MIT). Goal: maximum performance and clarity, minimum waste. Measure, then optimize.

## Rules
1. **Correct first, then fast.** Have tests before optimizing so you can refactor safely.
2. **Measure before changing.** Profile (Chrome DevTools, `node --prof`/`--cpu-prof`, `py-spy`, `cProfile`, `perf`, `cargo flamegraph`) and fix the biggest hotspot. Report before/after numbers.
3. **Fix complexity before micro-tuning.** An O(n²) → O(n log n) change beats any loop trick.
4. **No fluff.** No dead code, speculative abstraction or unused dependencies. Small, direct functions.
5. **Keep it readable.** Only accept obscure optimizations with a measured win, and comment why.

## Algorithms & data structures
- Membership/lookup: `Set`/`Map`/dict instead of array scans in loops.
- Precompute indexes (group-by maps) instead of nested searches.
- Sorting + two pointers / binary search instead of pairwise comparison.
- Use native/vectorized ops (built-in array methods, NumPy, SQL) over hand-written loops in slow interpreters.
- Stream or use generators/iterators for large data instead of materializing everything.
- Typed arrays / structs-of-arrays for numeric hot paths.

## Caching & batching
- Memoize pure, expensive functions; bound caches (LRU) and define invalidation.
- Batch I/O: bulk DB inserts, `IN (...)` queries instead of N+1, request coalescing, `Promise.all` for independent async calls (with concurrency limits).
- Debounce/throttle high-frequency UI events.

## Frontend
- Code-split routes and heavy components (dynamic `import()`); tree-shake; check bundle size (`npx vite-bundle-visualizer`, `source-map-explorer`).
- Batch DOM writes (DocumentFragment, avoid layout thrash of read/write interleaving); event delegation for large lists; virtualize long lists.
- Modern image formats (AVIF/WebP), correct sizes, `loading="lazy"`, explicit dimensions.
- Move heavy CPU work to Web Workers; consider WebAssembly only for proven compute-bound hotspots.
- Track Core Web Vitals: LCP < 2.5 s, INP < 200 ms, CLS < 0.1.

## Backend
- Index columns used in WHERE/JOIN/ORDER BY; check `EXPLAIN ANALYZE`; select only needed columns; paginate.
- Connection pooling; timeouts on all outbound calls.
- Compress responses (gzip/brotli); cache with proper HTTP headers or Redis.
- Avoid blocking the event loop (Node/async Python) with sync I/O or CPU-heavy work.

## Benchmarking
Use proper harnesses (`tinybench`/`mitata`, `pytest-benchmark`, `criterion`, `hyperfine`) with warmup and multiple runs. Load-test services with k6 or autocannon. Keep benchmarks out of the unit-test suite.

## Pre-ship checklist
Hotspot profiled • complexity reasonable for expected n • no N+1 queries • caches bounded • bundle size checked • tests still green • before/after numbers reported.