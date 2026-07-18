§SECTION: purpose
`src/tester/upload.ts` implements the upload measurement phase: pushing data to the server and converting transfer timing into an upload result. Open this page when upload Mbps is wrong or upload payload/concurrency behavior needs to change.

It mirrors download on the outbound path of the tester package.

§SECTION: architecture
Public surface is `measureUpload` alone. Related modules are pool, http-client, calculator, units, and the orchestrator. Timed uploads and shared stats utilities do the heavy lifting; this file owns the phase workflow.

§SECTION: key_types
- `measureUpload` — runs the upload phase and returns the measured result for `runSpeedTest`.

§SECTION: fit
Only `runSpeedTest` calls it; blast radius is `runSpeedTest` and `src/index.ts`. Changes here affect only the upload phase of the full run. No tests are listed in context.

§SECTION: search_question
how is upload speed measured
