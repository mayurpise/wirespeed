§SECTION: purpose
`fetchServerMeta` loads server and colo metadata for the current speed-test target. Open this entrypoint when location or server labels on a run are wrong or missing.

Implemented in `src/meta.ts` and invoked early in the full pipeline.

§SECTION: architecture
Only `runSpeedTest` calls it; the orchestrator sequences meta before or alongside measures. Blast radius is the full run path through `src/index.ts`.

§SECTION: key_types
- `fetchServerMeta` — retrieve server/colo metadata for display and run context.

§SECTION: fit
Sole caller is `runSpeedTest`; dependents are `runSpeedTest` and `src/index.ts`. Meta failures degrade labeling more than raw throughput math. No tests are listed in context.

§SECTION: search_question
how does fetchServerMeta load colo server metadata
