§SECTION: purpose
`ui` is the terminal presentation layer for wirespeed: live frames during a run, final plain/JSON results, theme colors, and spinner/progress widgets. Open this page when the on-screen layout, colors, or spinner behavior needs to change—not when measurement math is wrong.

It is the second-hottest package and the only place that turns measurement progress into what the user sees in the terminal.

§SECTION: architecture
The package is split across layout composition (`composeFrame`, `composeJson`, `composePlainResult`), components (`box`, `progressBar`, spinner helpers), theme tokens (`colors`, `symbols`, `unicode`, `latencyColor`), and a `Renderer` with `start` / `stop` / `update` lifecycle. Key files are `src/ui/components.ts`, `layout.ts`, `renderer.ts`, and `theme.ts`. The orchestrator’s `runSpeedTest` and the package entry `src/index.ts` drive the renderer and layout outputs.

§SECTION: key_types
- `Renderer` — owns start/stop/update for live terminal painting.
- `composeFrame` / `composeJson` / `composePlainResult` — build live and final output strings.
- `box`, `progressBar`, `getSpinnerFrame`, `resetSpinner`, `stripAnsi`, `padRight` — layout and widget primitives.
- `colors`, `symbols`, `unicode`, `latencyColor`, `spinner`, `spinnerFrame` — theme and spinner state.

§SECTION: fit
Callers and blast radius are `runSpeedTest` and `src/index.ts`. Layout or theme changes surface immediately in every CLI run; renderer lifecycle bugs freeze or flicker the live display. No tests are listed in context.

§SECTION: search_question
how does the terminal UI render speed test progress
