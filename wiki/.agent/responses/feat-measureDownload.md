§SECTION: purpose
The `measureDownload` feature is the product capability that measures download throughput during a speed test. Open this page when the download phase of the product is in scope, as opposed to low-level HTTP client details.

It is implemented in `src/tester/download.ts` and invoked from the full run.

§SECTION: architecture
Feature behavior is the `measureDownload` phase entry. `runSpeedTest` is the only caller; pool, http-client, and stats modules support it underneath. No separate feature module exists beyond the download file.

§SECTION: key_types
Feature surface is `measureDownload` at `src/tester/download.ts`.

§SECTION: fit
Caller and primary dependent is `runSpeedTest`, with blast radius also including `src/index.ts`. Failures break the download leg of every CLI run. No tests are listed in context.

§SECTION: search_question
how does the download measurement feature work
