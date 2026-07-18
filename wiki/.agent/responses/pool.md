§SECTION: purpose
`src/tester/pool.ts` runs concurrent measurement workers so download, upload, and latency phases can fan out work instead of serializing every request. Open this page when concurrency, worker lifecycle, or pool sizing is the problem.

It is shared infrastructure under all three measure modules.

§SECTION: architecture
Exports `runPool` and `worker`. Callers are `measureDownload`, `measureLatency`, and `measureUpload`; related pages are those three measure modules. The pool does not own HTTP itself—it schedules workers that the measures supply.

§SECTION: key_types
- `runPool` — drive a concurrent set of workers to completion for a phase.
- `worker` — unit of work executed inside the pool.

§SECTION: fit
All three measures depend on it; blast radius includes those measures plus `runSpeedTest` and `src/index.ts`. Pool bugs show up as under-utilized bandwidth or flaky multi-connection phases. No tests are listed in context.

§SECTION: search_question
how does the measurement worker pool run concurrent transfers
