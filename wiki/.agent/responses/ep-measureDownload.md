§SECTION: purpose
`measureDownload` is the phase entrypoint that runs a full download measurement and returns its result to the orchestrator. Open this entrypoint when the download phase of a run fails or returns bad numbers.

Resource is `src/tester/download.ts`.

§SECTION: architecture
Only `runSpeedTest` calls it. Underneath it uses pool, http-client, and stats (related modules) without exposing those as this entrypoint’s surface.

§SECTION: key_types
- `measureDownload` — execute the download measurement phase.

§SECTION: fit
Caller is `runSpeedTest`; blast radius includes `runSpeedTest` and `src/index.ts`. Phase failures break the download leg of the CLI. No tests are listed in context.

§SECTION: search_question
what is the measureDownload phase entrypoint
