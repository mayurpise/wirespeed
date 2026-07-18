§SECTION: purpose
The `runSpeedTest` feature is the full CLI pipeline: one call that sequences metadata, measurements, and rendering for a complete speed test. Open this page to see how the product’s primary feature is wired, before diving into individual measures.

Implementation lives in `src/orchestrator.ts`.

§SECTION: architecture
There is no separate feature package—the orchestrator’s `runSpeedTest` is the feature. The package entry `src/index.ts` is the only caller. Child behavior is delegated to meta, latency/download/upload measures, and the renderer (see those modules).

§SECTION: key_types
Feature focus is `runSpeedTest` in `src/orchestrator.ts`—the single full-run entry the CLI invokes.

§SECTION: fit
Called only from `src/index.ts`; blast radius is the same. Changing this feature rewrites the entire product path. No tests are listed in context.

§SECTION: search_question
how does the full speed test feature run end to end
