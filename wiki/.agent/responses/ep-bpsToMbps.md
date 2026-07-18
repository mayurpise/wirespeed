§SECTION: purpose
`bpsToMbps` converts raw bits-per-second rates into megabits-per-second for download and upload reporting. Open this entrypoint when Mbps figures disagree with underlying byte counts.

It is a pure unit helper in `src/stats/units.ts`.

§SECTION: architecture
Callers are `measureDownload` and `measureUpload`; there is no UI dependency here—only rate conversion before results flow upward. Blast radius includes those measures plus `runSpeedTest` and `src/index.ts`.

§SECTION: key_types
- `bpsToMbps` — bits-per-second to megabits-per-second conversion.

§SECTION: fit
Used by both throughput measures; a conversion bug scales every download and upload headline number. No tests are listed in context.

§SECTION: search_question
how are bits per second converted to Mbps
