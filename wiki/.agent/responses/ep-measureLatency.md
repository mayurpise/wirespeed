§SECTION: purpose
`measureLatency` is the phase entrypoint that samples network latency and returns the latency result to the orchestrator. Open this entrypoint when the latency phase fails or reports bad medians/jitter upstream.

Resource is `src/tester/latency.ts`.

§SECTION: architecture
Only `runSpeedTest` calls it. It relies on pool, http-client, and calculator helpers internally. Blast radius is the full run through `src/index.ts`.

§SECTION: key_types
- `measureLatency` — execute the latency measurement phase.

§SECTION: fit
Sole caller is `runSpeedTest`; dependents are `runSpeedTest` and `src/index.ts`. No tests are listed in context.

§SECTION: search_question
what is the measureLatency phase entrypoint
