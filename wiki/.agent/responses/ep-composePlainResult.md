§SECTION: purpose
`composePlainResult` formats the final human-readable speed-test summary after a run completes. Open this entrypoint when the plain-text final report is wrong but live frames look fine.

Implemented in `src/ui/layout.ts` alongside JSON and live composition.

§SECTION: architecture
Called only from `src/index.ts` for non-JSON final output. Uses unit formatters for speeds and latencies rather than remeasuring.

§SECTION: key_types
- `composePlainResult` — build the final plain-text result string.

§SECTION: fit
Caller and blast radius are `src/index.ts`. Edits change end-of-run text without touching live UI. No tests are listed in context.

§SECTION: search_question
how is the plain text final speed test result composed
