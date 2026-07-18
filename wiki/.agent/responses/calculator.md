§SECTION: purpose
`src/stats/calculator.ts` holds the numeric aggregates used by measurement phases: bandwidth aggregation, percentiles, exponential moving average, jitter, and median latency. Open this page when sample math—not unit labels or HTTP timing—is incorrect.

It is pure calculation with no I/O of its own.

§SECTION: architecture
Public surface: `computeAggregateBandwidth`, `percentile`, `ema`, `computeJitter`, `computeMedianLatency`. Callers are the three measure functions; related modules are download, latency, and upload. Layout and formatters live elsewhere—this file only reduces sample series.

§SECTION: key_types
- `computeAggregateBandwidth` — combine transfer samples into a bandwidth figure.
- `percentile` / `ema` — distribution and smoothed series helpers.
- `computeJitter` / `computeMedianLatency` — latency-side aggregates from sample lists.

§SECTION: fit
Used by `measureDownload`, `measureLatency`, and `measureUpload`; blast radius continues to `runSpeedTest` and `src/index.ts`. Wrong formulas rewrite headline numbers on every run. No tests are listed in context.

§SECTION: search_question
how are bandwidth percentile ema jitter and median latency computed
