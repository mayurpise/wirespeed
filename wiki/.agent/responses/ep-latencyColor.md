§SECTION: purpose
`latencyColor` maps a latency value to a terminal color for live display. Open this entrypoint when latency color thresholds or palette mapping look wrong.

Defined in `src/ui/theme.ts`.

§SECTION: architecture
Called only by `composeFrame`. Blast radius includes `composeFrame` and renderer `start`/`stop`. Pure presentation—no measurement side effects.

§SECTION: key_types
- `latencyColor` — choose a display color for a latency reading.

§SECTION: fit
Used by live frame composition; recoloring here changes latency highlighting on every interactive run. No tests are listed in context.

§SECTION: search_question
how is latency color chosen for the terminal UI
