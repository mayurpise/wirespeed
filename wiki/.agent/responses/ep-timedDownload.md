§SECTION: purpose
`timedDownload` performs a single timed download transfer used by measurement phases. Open this entrypoint when individual download request timing is wrong.

Resource is `src/tester/http-client.ts`.

§SECTION: architecture
Callers are `measureDownload` and `measureLatency` (latency may use download-style probes). Blast radius includes those measures plus `runSpeedTest` and `src/index.ts`.

§SECTION: key_types
- `timedDownload` — one timed download HTTP transfer.

§SECTION: fit
Shared by download and latency phases; client bugs corrupt samples before aggregation. No tests are listed in context.

§SECTION: search_question
how does timedDownload time a single download request
