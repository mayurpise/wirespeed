§SECTION: purpose
`ema` computes an exponential moving average over a sample series, used by download and upload measurement to smooth rates. Open this entrypoint when smoothed bandwidth trails raw samples incorrectly.

Pure calculator helper in `src/stats/calculator.ts`.

§SECTION: architecture
Callers are `measureDownload` and `measureUpload`. No UI path—only phase math. Blast radius includes those measures plus `runSpeedTest` and `src/index.ts`.

§SECTION: key_types
- `ema` — exponential moving average over numeric samples.

§SECTION: fit
Both throughput measures depend on it; EMA bugs change how live rates evolve during transfer phases. No tests are listed in context.

§SECTION: search_question
how is exponential moving average used for bandwidth
