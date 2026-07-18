§SECTION: purpose
`src/ui/components.ts` provides terminal widgets used to build frames: boxes, progress bars, spinner frames, and ANSI stripping. Open this page when a visual primitive is wrong, not when overall page layout composition is the issue.

These are leaf UI helpers consumed by layout and the renderer start path.

§SECTION: architecture
Public surface: `box`, `progressBar`, `getSpinnerFrame`, `resetSpinner`, `stripAnsi`, plus `spinner` / `spinnerFrame` state. Callers are `composeFrame`, `padRight`, and `start`; related modules are layout and renderer. Theme colors live in theme.ts, not here.

§SECTION: key_types
- `box` — framed multi-line region for terminal layout.
- `progressBar` — bar widget for phase progress.
- `getSpinnerFrame` / `resetSpinner` / `spinner` / `spinnerFrame` — animated spinner state and frames.
- `stripAnsi` — remove ANSI sequences when measuring or printing plain width.

§SECTION: fit
Used by frame composition and renderer start; blast radius includes `composeFrame`, `padRight`, `start`, and `stop`. Widget bugs misdraw live UI without changing measured numbers. No tests are listed in context.

§SECTION: search_question
how do terminal box spinner and progress bar components work
