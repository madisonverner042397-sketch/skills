---
name: "java-audio-filters"
description: "Reference implementations of audio filters in Java. Use when working with EMA or IIR filters, adapting TheAlgorithms/Java audiofilters, or reviewing smoothing/filter code."
---

# Java Audio Filters

Reference implementations of common audio filters from TheAlgorithms/Java.

## When to Use
- User asks about exponential moving average (EMA) or IIR filters
- Needs a simple Java implementation for signal smoothing
- Adapting or reviewing the TheAlgorithms/Java audiofilters package

## Source
`TheAlgorithms/Java` → `src/main/java/com/thealgorithms/audiofilters/EMAFilter.java` and `IIRFilter.java` (tests under `src/test/java/com/thealgorithms/audiofilters/`). Fetch with `gh api repos/TheAlgorithms/Java/contents/<path>` or WebFetch on the raw URL.

## Available Implementations

### EMAFilter
- Simple exponential moving average
- Constructor: `EMAFilter(double alpha)` where `0 < alpha <= 1`
- `apply(double[] audioSignal)` processes an entire array
- Formula: `EMA = alpha * current + (1 - alpha) * previousEMA`

### IIRFilter
- N-order infinite impulse response filter
- Assumes inputs normalized to `[-1, 1]`
- Constructor: `IIRFilter(int order)`
- `setCoeffs(double[] aCoeffs, double[] bCoeffs)` sets denominator/numerator coefficients
- `process(double sample)` filters one sample at a time using history buffers

## Notes
- Both classes are educational implementations from TheAlgorithms/Java.
- EMA is a special case of an IIR filter.
- Neither class is thread-safe.
- For production use, consider more complete libraries or additional validation.
- Related streaming filters (Kalman, Hampel, Median, Complementary) live in the `streaming` package; see the `java-algorithms` skill.