§SECTION: purpose
`resetSpinner` resets spinner animation state so a new live render starts from a known frame. Open this entrypoint when spinners resume mid-cycle after restart or show stale frames.

Lives in `src/ui/components.ts`.

§SECTION: architecture
Called by renderer `start`. Blast radius is limited to `start` in context—lifecycle setup rather than every paint. Pairs with `getSpinnerFrame` for animation.

§SECTION: key_types
- `resetSpinner` — clear spinner state before a new render session.

§SECTION: fit
Only `start` calls it; wrong reset leaves leftover spinner state across runs. No tests are listed in context.

§SECTION: search_question
how is the terminal spinner state reset
