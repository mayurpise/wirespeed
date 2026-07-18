§SECTION: purpose
`src/stats/units.ts` converts and formats quantities for display and measure helpers: bits-per-second to Mbps, plus human-readable bytes, speeds, and latencies. Open this page when labels or unit conversion look wrong while raw samples are fine.

It is shared by measurement phases and layout composition.

§SECTION: architecture
Exports `bpsToMbps`, `formatBytes`, `formatSpeed`, and `formatLatency`. Callers include `measureDownload`, `measureUpload`, `composeFrame`, and `composePlainResult`. Related modules are download, upload, and layout. Calculator stays separate—this file is conversion and presentation strings.

§SECTION: key_types
- `bpsToMbps` — convert bits-per-second into megabits-per-second.
- `formatBytes` / `formatSpeed` / `formatLatency` — string formatters for UI and plain results.

§SECTION: fit
Direct callers are measures and frame/plain composition; blast radius also includes `runSpeedTest`, `src/index.ts`, and renderer `start`/`stop`. Formatter changes alter every on-screen number without touching HTTP. No tests are listed in context.

§SECTION: search_question
how are speed byte and latency units formatted
