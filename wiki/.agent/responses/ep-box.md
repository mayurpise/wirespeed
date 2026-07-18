§SECTION: purpose
`box` is the terminal framing helper that draws a bordered multi-line region for live UI. Open this entrypoint when box borders or content framing look wrong inside composed frames.

It lives in `src/ui/components.ts` as a leaf widget used by layout.

§SECTION: architecture
`composeFrame` is the direct caller; the function sits beside other components and has no measure dependencies. Blast radius reaches renderer `start`/`stop` through the live frame path.

§SECTION: key_types
- `box` — wrap content in a terminal box for layout composition.

§SECTION: fit
Called by `composeFrame`; dependents include `composeFrame`, `start`, and `stop`. Broken boxing misdraws live frames without changing measured values. No tests are listed in context.

§SECTION: search_question
how does the terminal box component draw frames
