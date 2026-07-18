§SECTION: purpose
The `measureUpload` feature is the product capability that measures upload throughput during a speed test. Open this page when the upload phase of the product is in scope.

It is implemented in `src/tester/upload.ts` and driven by the orchestrator.

§SECTION: architecture
Feature behavior is the `measureUpload` phase entry. Only `runSpeedTest` calls it; supporting machinery is pool, http-client, and stats. Structure mirrors the download feature on the outbound path.

§SECTION: key_types
Feature surface is `measureUpload` at `src/tester/upload.ts`.

§SECTION: fit
Caller is `runSpeedTest`; blast radius is `runSpeedTest` and `src/index.ts`. Changes affect only the upload leg of the full run. No tests are listed in context.

§SECTION: search_question
how does the upload measurement feature work
