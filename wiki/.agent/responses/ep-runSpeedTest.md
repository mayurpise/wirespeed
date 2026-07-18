§SECTION: purpose
`runSpeedTest` is the top-level entrypoint that sequences a complete speed test for the CLI. Open this entrypoint to understand full-run order or to change phase orchestration.

Implemented in `src/orchestrator.ts`.

§SECTION: architecture
Only `src/index.ts` calls it. It is the application conductor over meta, measures, and renderer rather than a measurement primitive itself.

§SECTION: key_types
- `runSpeedTest` — run the full speed-test pipeline and return results.

§SECTION: fit
Caller and blast radius are `src/index.ts`. Changes rewrite the entire product path. No tests are listed in context.

§SECTION: search_question
what is the runSpeedTest CLI entrypoint
