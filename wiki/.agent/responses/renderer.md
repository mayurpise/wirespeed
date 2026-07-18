§SECTION: purpose
`src/ui/renderer.ts` owns the live terminal render lifecycle: starting the display, updating it as the test progresses, and stopping cleanly at the end. Open this page when the screen does not refresh, freezes, or fails to restore the terminal after a run.

It is the runtime driver that layout composition feeds into.

§SECTION: architecture
Public surface is the `Renderer` class with `start`, `stop`, and `update` methods. Callers are `runSpeedTest` and `src/index.ts`. Related modules are layout and components—the renderer does not measure network traffic; it paints composed frames.

§SECTION: key_types
- `Renderer` — class holding terminal render state for a run.
- `start` / `update` / `stop` — begin live painting, refresh with new state, and tear down.

§SECTION: fit
Used by the orchestrator and package entry; same pair is the blast radius. Lifecycle bugs affect every interactive CLI session. No tests are listed in context.

§SECTION: search_question
how does the Renderer start update and stop live terminal output
