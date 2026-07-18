§SECTION: purpose
`src/orchestrator.ts` sequences a full speed test: server meta, latency, download, upload, and UI rendering through a single `runSpeedTest` entry. Open this page to understand the end-to-end run order or to add/remove a phase of the CLI test.

It is the application-level conductor; measurement and UI stay in their packages.

§SECTION: architecture
The only public export is `runSpeedTest`. Related modules are meta, download, latency, upload, and renderer—matching the orchestrator’s dependency edges into those files. The package entry `src/index.ts` is the sole caller, so CLI startup funnels here.

§SECTION: key_types
- `runSpeedTest` — full pipeline: resolve meta, measure latency/download/upload, drive the renderer, and return results for the entrypoint.

§SECTION: fit
Called only from `src/index.ts`; blast radius is the same. Changing phase order or error handling here rewrites the whole CLI experience. No tests are listed in context.

§SECTION: search_question
how does runSpeedTest orchestrate a full speed test
