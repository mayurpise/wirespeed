§SECTION: purpose
`stats` turns raw measurement samples into rates, aggregates, and display strings: Mbps conversion, percentiles, EMA, jitter, median latency, and byte/speed/latency formatters. Open this page when numbers look wrong after the transfer path is correct, or when CLI formatting of speeds and times needs to change.

It sits under both the tester measures and the UI layout path, so it is shared infrastructure rather than a user-facing entrypoint on its own.

§SECTION: architecture
Two key files: `src/stats/calculator.ts` for numeric aggregates (`computeAggregateBandwidth`, `computeJitter`, `computeMedianLatency`, `ema`, `percentile`) and `src/stats/units.ts` for unit conversion and formatting (`bpsToMbps`, `formatBytes`, `formatLatency`, `formatSpeed`). Callers are `composeFrame`, `composePlainResult`, `measureDownload`, `measureLatency`, and `measureUpload`—so both live UI and measurement phases depend on the same math.

§SECTION: key_types
- `computeAggregateBandwidth`, `percentile`, `ema` — bandwidth and sample-series math used by download/upload.
- `computeJitter`, `computeMedianLatency` — latency-side aggregates.
- `bpsToMbps` — bits-per-second to megabits conversion.
- `formatBytes`, `formatSpeed`, `formatLatency` — human-readable strings for layout and plain results.

§SECTION: fit
Direct callers are the three measures plus frame/plain result composition. Blast radius extends further to `runSpeedTest`, `src/index.ts`, and renderer `start`/`stop`—a formatter or aggregate change rewrites nearly every number the CLI shows. No tests are listed in context.

§SECTION: search_question
how are bandwidth jitter and latency stats calculated
