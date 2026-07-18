§SECTION: purpose
`computeMedianLatency` reduces latency samples to a median value for reporting. Open this entrypoint when median latency disagrees with the sample series.

It sits in `src/stats/calculator.ts` and is used only by the latency phase.

§SECTION: architecture
Caller is `measureLatency`. Internally it sits above lower helpers such as percentile on the calculator surface. Blast radius includes the latency phase and full run entrypoints.

§SECTION: key_types
- `computeMedianLatency` — median of a latency sample list.

§SECTION: fit
Used only by `measureLatency`; dependents include `measureLatency`, `runSpeedTest`, and `src/index.ts`. No tests are listed in context.

§SECTION: search_question
how is median latency computed
