§SECTION: purpose
`measureUpload` is the phase entrypoint that runs a full upload measurement and returns its result to the orchestrator. Open this entrypoint when the upload phase fails or returns bad numbers.

Resource is `src/tester/upload.ts`.

§SECTION: architecture
Only `runSpeedTest` calls it. Structure mirrors download: pool concurrency, timed uploads, and stats aggregation underneath.

§SECTION: key_types
- `measureUpload` — execute the upload measurement phase.

§SECTION: fit
Caller is `runSpeedTest`; blast radius includes `runSpeedTest` and `src/index.ts`. No tests are listed in context.

§SECTION: search_question
what is the measureUpload phase entrypoint
