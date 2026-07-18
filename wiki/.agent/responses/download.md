§SECTION: purpose
`src/tester/download.ts` implements the download measurement phase: how wirespeed loads data from the server and turns transfer timing into a download result. Open this page when download Mbps is wrong or download concurrency/timing needs tuning.

It is the download half of the tester package’s measure trio.

§SECTION: architecture
Public surface is a single function, `measureDownload`. Related modules are pool, http-client, calculator, units, and the orchestrator that invokes it. Internally it relies on pooled timed downloads and stats conversion rather than reimplementing HTTP or formatting.

§SECTION: key_types
- `measureDownload` — runs the download phase and returns the measured result for `runSpeedTest`.

§SECTION: fit
Only `runSpeedTest` calls it; dependents are `runSpeedTest` and `src/index.ts`. Failures here break the download phase of every CLI run. No tests are listed in context.

§SECTION: search_question
how is download speed measured
