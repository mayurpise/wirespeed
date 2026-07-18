§SECTION: purpose
`tester` owns all network measurement for the speed test: download throughput, upload throughput, and latency. It is the highest-hotspot package in the tree—open this page when you need to change how traffic is generated, pooled, or timed against the server.

The package is the production surface that `runSpeedTest` calls for every measurement phase. If a number on the CLI is wrong, start here before looking at UI or stats formatting.

§SECTION: architecture
The public surface splits by phase: `measureDownload`, `measureUpload`, and `measureLatency` are the phase entrypoints; `runPool` and `worker` handle concurrent work; `timedDownload` / `timedUpload` and `parseServerTiming` sit on the HTTP client path. Key files map cleanly: download, upload, latency, pool, and http-client under `src/tester/`. The orchestrator sequences these measures and is the sole non-package caller.

§SECTION: key_types
- `measureDownload` / `measureUpload` / `measureLatency` — run one full measurement phase and return results for the orchestrator.
- `runPool` / `worker` — concurrency helpers that fan out timed transfers.
- `timedDownload` / `timedUpload` — single-request transfer timers on the HTTP client path.
- `parseServerTiming` — extracts timing metadata from server responses when present.

§SECTION: fit
Only `runSpeedTest` calls into this package; dependents are `runSpeedTest` and `src/index.ts`. Changing any measure or pool behavior breaks the full CLI run. No tests are listed in context for this module.

§SECTION: search_question
how does the tester measure download upload and latency
