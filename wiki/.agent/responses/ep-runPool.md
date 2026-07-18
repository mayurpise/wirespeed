§SECTION: purpose
`runPool` executes a concurrent worker pool for measurement phases so multiple timed transfers can run together. Open this entrypoint when concurrency, completion, or worker fan-out is wrong.

Resource is `src/tester/pool.ts`.

§SECTION: architecture
Callers are all three measures: `measureDownload`, `measureLatency`, and `measureUpload`. Blast radius includes those measures plus `runSpeedTest` and `src/index.ts`.

§SECTION: key_types
- `runPool` — run workers concurrently to completion for a measurement phase.

§SECTION: fit
Shared by every measure phase; pool bugs affect download, upload, and latency concurrency. No tests are listed in context.

§SECTION: search_question
how does runPool execute concurrent measurement workers
