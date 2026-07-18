§SECTION: purpose
`percentile` computes a percentile from a numeric sample list. Open this entrypoint when median or other percentile-based latency stats look wrong at the sample-reduction layer.

Lives in `src/stats/calculator.ts` as a low-level helper.

§SECTION: architecture
Caller is `computeMedianLatency`; blast radius extends through that helper to `measureLatency` and `runSpeedTest`. No direct UI callers.

§SECTION: key_types
- `percentile` — select a percentile value from a sample series.

§SECTION: fit
Used by median latency computation; bugs here skew latency medians and anything built on them. No tests are listed in context.

§SECTION: search_question
how is percentile computed for latency samples
