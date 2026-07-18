§SECTION: purpose
`src/ui/layout.ts` composes the terminal frames and final result payloads: live multi-line frames, JSON output, and plain-text results. Open this page when the structure of what is printed (not the measurement values themselves) needs to change.

It is the composition layer between theme/components and the renderer lifecycle.

§SECTION: architecture
Exports `composeFrame` for live UI, `composeJson` and `composePlainResult` for final outputs, and `padRight` for alignment. It depends on components, theme, and units (related modules). Callers are the package entry `src/index.ts` and the renderer’s `start`/`stop` path that refresh or finalize display.

§SECTION: key_types
- `composeFrame` — builds the live multi-line terminal frame during a run.
- `composeJson` / `composePlainResult` — serialize final results for machine- or human-readable output.
- `padRight` — column alignment helper for fixed-width layout.

§SECTION: fit
Used by `src/index.ts` and renderer `start`/`stop`; same set is the blast radius. Frame composition bugs show up as misaligned or incomplete live UI and bad final summaries. No tests are listed in context.

§SECTION: search_question
how are live and final speed test frames composed
