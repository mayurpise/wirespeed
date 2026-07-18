§SECTION: purpose
`progressBar` draws a terminal progress bar widget for live phase progress. Open this entrypoint when the bar width, fill, or empty segments look wrong.

Implemented in `src/ui/components.ts`.

§SECTION: architecture
Called by `composeFrame` during live paints. Blast radius includes `composeFrame` and renderer `start`/`stop`. Presentation only—no measurement math.

§SECTION: key_types
- `progressBar` — render a progress bar string for the current phase progress.

§SECTION: fit
Used only via frame composition; bar bugs misdraw progress without changing rates. No tests are listed in context.

§SECTION: search_question
how does the terminal progress bar render
