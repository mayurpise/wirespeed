§SECTION: purpose
`computeAggregateBandwidth` reduces a set of transfer samples into a single bandwidth figure for download and upload phases. Open this entrypoint when aggregated Mbps looks wrong despite sane individual samples.

It is a calculator helper in `src/stats/calculator.ts`.

§SECTION: architecture
Callers are `measureDownload` and `measureUpload`. Pure math—no I/O. Blast radius extends through those measures to `runSpeedTest` and `src/index.ts`.

§SECTION: key_types
- `computeAggregateBandwidth` — aggregate sample bandwidth into one rate.

§SECTION: fit
Both throughput measures depend on it; formula changes rewrite headline download and upload numbers. No tests are listed in context.

§SECTION: search_question
how is aggregate bandwidth computed from samples
