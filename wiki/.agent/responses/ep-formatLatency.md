§SECTION: purpose
`formatLatency` formats latency values into human-readable strings for live frames and plain results. Open this entrypoint when latency labels (ms units, precision) look wrong.

Lives in `src/stats/units.ts`.

§SECTION: architecture
Callers are `composeFrame` and `composePlainResult`. Blast radius includes those composers plus `src/index.ts` and renderer `start`/`stop`.

§SECTION: key_types
- `formatLatency` — string formatting for latency values.

§SECTION: fit
Used by live and final human-readable composition paths. Formatter changes recolor every latency string the CLI prints. No tests are listed in context.

§SECTION: search_question
how is latency formatted for the terminal
