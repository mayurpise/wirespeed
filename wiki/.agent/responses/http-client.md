§SECTION: purpose
`src/tester/http-client.ts` is the low-level transfer timer for wirespeed: single timed downloads, timed uploads, and parsing of server-timing headers. Open this page when individual request timing or server-timing interpretation is wrong, not when phase-level aggregation is the issue.

All three measurement phases share this client path.

§SECTION: architecture
Public surface is `timedDownload`, `timedUpload`, and `parseServerTiming`. Callers are `measureDownload`, `measureLatency`, and `measureUpload`; related modules are the three measure files. There is no higher-level orchestration here—only one-shot timed HTTP work used by pool workers and phase logic.

§SECTION: key_types
- `timedDownload` — perform and time a download transfer.
- `timedUpload` — perform and time an upload transfer.
- `parseServerTiming` — read server-timing metadata from responses when available.

§SECTION: fit
Used by all three measures; blast radius extends through them to `runSpeedTest` and `src/index.ts`. A bug here corrupts every phase that issues timed traffic. No tests are listed in context.

§SECTION: search_question
how are timed HTTP download and upload requests performed
