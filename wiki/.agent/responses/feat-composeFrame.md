§SECTION: purpose
The `composeFrame` feature is the live terminal layout path: it turns current test state into the multi-line frame shown while a speed test is running. Open this page when the in-progress UI structure is wrong, not when JSON or plain final results need work.

It is implemented in `src/ui/layout.ts` and driven by the renderer lifecycle.

§SECTION: architecture
There is no separate feature package—behavior lives in layout’s `composeFrame`. The renderer’s `start` and `stop` call into it so each paint cycle (and finalization) uses the same composition path. Related collaborators are components, theme, and units under the ui/stats packages.

§SECTION: key_types
Public surface for this feature is the `composeFrame` composition entry in `src/ui/layout.ts`. Other layout exports (JSON/plain) are adjacent but not this feature’s focus.

§SECTION: fit
Callers and blast radius are renderer `start` and `stop`. Changing frame composition immediately affects every live update during a run. No tests are listed in context.

§SECTION: search_question
how is the live speed test frame composed
