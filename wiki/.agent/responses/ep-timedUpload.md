§SECTION: purpose
`timedUpload` performs a single timed upload transfer used by the upload measurement phase. Open this entrypoint when individual upload request timing is wrong.

Resource is `src/tester/http-client.ts`.

§SECTION: architecture
Only `measureUpload` calls it. Blast radius includes `measureUpload`, `runSpeedTest`, and `src/index.ts`. Sibling of `timedDownload` on the same client module.

§SECTION: key_types
- `timedUpload` — one timed upload HTTP transfer.

§SECTION: fit
Sole measure caller is `measureUpload`; failures break upload samples before aggregation. No tests are listed in context.

§SECTION: search_question
how does timedUpload time a single upload request
