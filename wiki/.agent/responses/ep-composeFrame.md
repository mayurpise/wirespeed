§SECTION: purpose
`composeFrame` builds the multi-line live terminal frame shown while a speed test is running. Open this entrypoint when in-progress UI structure or field placement is wrong.

Implemented in `src/ui/layout.ts` and driven by the renderer lifecycle.

§SECTION: architecture
Callers are renderer `start` and `stop`, so each live paint and finalization goes through the same composition function. It pulls in components, theme, and unit formatters from related modules.

§SECTION: key_types
- `composeFrame` — assemble the live terminal frame from current test state.

§SECTION: fit
Blast radius is `start` and `stop`. Frame bugs appear immediately in interactive runs. No tests are listed in context.

§SECTION: search_question
how is the live composeFrame terminal layout built
