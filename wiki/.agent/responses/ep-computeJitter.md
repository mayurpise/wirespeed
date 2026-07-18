§SECTION: purpose
`computeJitter` derives jitter from latency samples for the latency measurement phase. Open this entrypoint when jitter is wrong but raw latency samples look fine.

Lives in `src/stats/calculator.ts` as latency-side math.

§SECTION: architecture
Only `measureLatency` calls it. Result flows up through the latency phase into the full run. No download/upload callers.

§SECTION: key_types
- `computeJitter` — compute jitter from a latency sample series.

§SECTION: fit
Caller is `measureLatency`; blast radius includes `measureLatency`, `runSpeedTest`, and `src/index.ts`. No tests are listed in context.

§SECTION: search_question
how is network jitter computed from latency samples
