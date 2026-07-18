§SECTION: purpose
`getSpinnerFrame` returns the current spinner glyph frame for the live terminal UI. Open this entrypoint when the spinner freezes, skips, or shows the wrong character.

Implemented in `src/ui/components.ts` as part of spinner state.

§SECTION: architecture
Called by `composeFrame` each paint. Blast radius reaches `composeFrame` and renderer `start`/`stop`. Pair with `resetSpinner` for lifecycle.

§SECTION: key_types
- `getSpinnerFrame` — advance/read the current spinner frame string.

§SECTION: fit
Only `composeFrame` calls it; dependents include live render lifecycle. No tests are listed in context.

§SECTION: search_question
how does the terminal spinner frame advance
