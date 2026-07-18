§SECTION: purpose
`stripAnsi` removes ANSI escape sequences from strings so width calculations and plain printing ignore color codes. Open this entrypoint when padding or box widths are wrong because of invisible escape sequences.

Lives in `src/ui/components.ts`.

§SECTION: architecture
Callers are `box` and `padRight`; blast radius expands to those helpers plus `composeFrame` and renderer `start`/`stop`. Pure string utility.

§SECTION: key_types
- `stripAnsi` — strip ANSI codes from a terminal string.

§SECTION: fit
Layout primitives depend on it for correct visual width; bugs misalign columns and boxes. No tests are listed in context.

§SECTION: search_question
how are ANSI codes stripped for terminal width
