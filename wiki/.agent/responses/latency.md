§SECTION: purpose
`src/tester/latency.ts` implements the latency measurement phase: sampling round-trip delay and producing the latency result the orchestrator and UI display. Open this page when latency, jitter inputs, or median latency feel wrong at the phase level.

It is the third measure alongside download and upload.

§SECTION: architecture
Public surface is `measureLatency` only. Related modules are pool, http-client, calculator, and the orchestrator that sequences the phase. Latency samples feed calculator helpers rather than formatting directly in this file.

§SECTION: key_types
- `measureLatency` — runs the latency phase and returns results for `runSpeedTest`.

§SECTION: fit
Only `runSpeedTest` calls it; dependents are `runSpeedTest` and `src/index.ts`. Changes affect the latency portion of every full run. No tests are listed in context.

§SECTION: search_question
how is network latency measured
