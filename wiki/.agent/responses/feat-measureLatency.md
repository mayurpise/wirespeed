§SECTION: purpose
The `measureLatency` feature is the product capability that measures network latency during a speed test. Open this page when latency results or the latency phase order in a run are the concern.

It is implemented in `src/tester/latency.ts` and invoked from `runSpeedTest`.

§SECTION: architecture
Feature behavior is the `measureLatency` phase entry. The orchestrator is the sole caller; pool, http-client, and calculator support sample collection and aggregation underneath.

§SECTION: key_types
Feature surface is `measureLatency` at `src/tester/latency.ts`.

§SECTION: fit
Caller is `runSpeedTest`; blast radius includes `runSpeedTest` and `src/index.ts`. Latency-phase changes do not by themselves alter download/upload math. No tests are listed in context.

§SECTION: search_question
how does the latency measurement feature work
