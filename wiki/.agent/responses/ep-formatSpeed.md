§SECTION: purpose
`formatSpeed` formats throughput values into human-readable speed strings for live frames and plain results. Open this entrypoint when Mbps/Gbps labels or precision look wrong.

Lives in `src/stats/units.ts` beside other formatters.

§SECTION: architecture
Callers are `composeFrame` and `composePlainResult`. Blast radius includes those paths plus `src/index.ts` and renderer `start`/`stop`. Measurement math stays in calculator; this is display only.

§SECTION: key_types
- `formatSpeed` — string formatting for throughput speeds.

§SECTION: fit
Used by live frame and plain result composition. Changes rewrite every speed label without altering raw rates. No tests are listed in context.

§SECTION: search_question
how is network speed formatted for the terminal
