§SECTION: purpose
`composeJson` serializes the final speed-test result as JSON for machine-readable CLI output. Open this entrypoint when JSON shape or fields of the final report are wrong.

It lives in `src/ui/layout.ts` next to plain-text and live frame composers.

§SECTION: architecture
Only `src/index.ts` calls it—the package entry chooses JSON mode after the run completes. It does not drive live rendering.

§SECTION: key_types
- `composeJson` — produce the final JSON result payload.

§SECTION: fit
Caller and blast radius are `src/index.ts`. Changes affect JSON output mode only. No tests are listed in context.

§SECTION: search_question
how is the final speed test result serialized as JSON
