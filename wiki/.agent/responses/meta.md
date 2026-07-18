§SECTION: purpose
`src/meta.ts` resolves server and colo metadata for a run—city labels and related server info used when presenting where the test is hitting. Open this page when colo naming or server-meta fetch behavior needs to change.

It is a small, single-file module with one fetch entrypoint and a city lookup table.

§SECTION: architecture
Public surface is `fetchServerMeta` plus the `COLO_CITIES` map. The orchestrator’s `runSpeedTest` is the only caller; related page is the orchestrator module. There are no child modules—everything lives in `src/meta.ts`.

§SECTION: key_types
- `fetchServerMeta` — loads server/colo metadata for the current test target.
- `COLO_CITIES` — static mapping of colo identifiers to city names for display.

§SECTION: fit
Only `runSpeedTest` uses this module; dependents are `runSpeedTest` and `src/index.ts`. Broken meta fetch degrades location labeling on a full run without stopping measurement itself. No tests are listed in context.

§SECTION: search_question
how is server colo metadata fetched
