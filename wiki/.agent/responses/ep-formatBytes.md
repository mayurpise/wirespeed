§SECTION: purpose
`formatBytes` turns a byte count into a human-readable size string for display. Open this entrypoint when byte labels (KB/MB/etc.) look wrong.

It is a pure formatter in `src/stats/units.ts`.

§SECTION: architecture
Context lists no callers for this entrypoint—it is a leaf on the units surface, available for layout and measures even if the graph currently shows no direct call edges. Related siblings are speed and latency formatters in the same file.

§SECTION: key_types
- `formatBytes` — human-readable byte-count formatting.

§SECTION: fit
No callers or blast-radius entries are listed in context; treat it as an untested leaf formatter whose consumers are not currently edge-linked in the graph.

§SECTION: search_question
how are byte counts formatted for display
