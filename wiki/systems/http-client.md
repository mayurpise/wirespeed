---
description: 'Module **http-client**. at `src/tester/http-client.ts`. API: `parseServerTiming`,
  `timedDownload`, `timedUpload`. files `http-client.ts`. 3 caller(s), 5 dependent(s)'
resource: src/tester/http-client.ts
title: http-client
type: Module
x-callers:
- measureDownload
- measureLatency
- measureUpload
x-grounded-paths:
- src/tester/http-client.ts
x-hotspot-score: 3.0
---

## What it is

`src/tester/http-client.ts` is the low-level transfer timer for wirespeed: single timed downloads, timed uploads, and parsing of server-timing headers. Open this page when individual request timing or server-timing interpretation is wrong, not when phase-level aggregation is the issue.

All three measurement phases share this client path.

## How it works

Public surface is `timedDownload`, `timedUpload`, and `parseServerTiming`. Callers are `measureDownload`, `measureLatency`, and `measureUpload`; related modules are the three measure files. There is no higher-level orchestration here—only one-shot timed HTTP work used by pool workers and phase logic.

**Source map**

- `src/tester/` — `http-client.ts`

## Public API

- `timedDownload` — perform and time a download transfer.
- `timedUpload` — perform and time an upload transfer.
- `parseServerTiming` — read server-timing metadata from responses when available.


- `parseServerTiming`
- `timedDownload`
- `timedUpload`

## How it fits

Used by all three measures; blast radius extends through them to `runSpeedTest` and `src/index.ts`. A bug here corrupts every phase that issues timed traffic. No tests are listed in context.

**Used by (product)**

- `measureDownload`
- `measureLatency`
- `measureUpload`

**Blast radius** — about **5** dependent(s) may need review:

- `measureDownload`
- `measureLatency`
- `measureUpload`
- `runSpeedTest`
- `src/index.ts`

## See also

- [download](../systems/download.md)
- [latency](../systems/latency.md)
- [upload](../systems/upload.md)
