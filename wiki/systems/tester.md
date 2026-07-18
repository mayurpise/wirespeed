---
description: 'Module **tester**. API: `measureDownload`, `measureLatency`, `measureUpload`,
  `parseServerTiming`. files `download.ts`, `http-client.ts`, `latency.ts`. 1 caller(s),
  2 dependent(s)'
resource: tester
title: tester
type: Module
x-callers:
- runSpeedTest
x-grounded-paths:
- src/tester/download.ts
- src/tester/http-client.ts
- src/tester/latency.ts
- src/tester/pool.ts
- src/tester/upload.ts
x-hotspot-score: 15.0
---

## What it is

`tester` owns all network measurement for the speed test: download throughput, upload throughput, and latency. It is the highest-hotspot package in the tree—open this page when you need to change how traffic is generated, pooled, or timed against the server.

The package is the production surface that `runSpeedTest` calls for every measurement phase. If a number on the CLI is wrong, start here before looking at UI or stats formatting.

## How it works

The public surface splits by phase: `measureDownload`, `measureUpload`, and `measureLatency` are the phase entrypoints; `runPool` and `worker` handle concurrent work; `timedDownload` / `timedUpload` and `parseServerTiming` sit on the HTTP client path. Key files map cleanly: download, upload, latency, pool, and http-client under `src/tester/`. The orchestrator sequences these measures and is the sole non-package caller.

```mermaid
flowchart LR
    n_src_2f_tester_2f_download_2e_ts["download.ts"] --> n_src_2f_tester_2f_http_2d_client_2e_ts["http-client.ts"]
    n_src_2f_tester_2f_download_2e_ts["download.ts"] --> n_src_2f_tester_2f_pool_2e_ts["pool.ts"]
    n_src_2f_tester_2f_download_2e_ts["download.ts"] --> n_src_2f_tester_2f_types_2e_ts["types.ts"]
    n_src_2f_tester_2f_http_2d_client_2e_ts["http-client.ts"] --> n_src_2f_tester_2f_types_2e_ts["types.ts"]
    n_src_2f_tester_2f_latency_2e_ts["latency.ts"] --> n_src_2f_tester_2f_http_2d_client_2e_ts["http-client.ts"]
    n_src_2f_tester_2f_latency_2e_ts["latency.ts"] --> n_src_2f_tester_2f_pool_2e_ts["pool.ts"]
    n_src_2f_tester_2f_latency_2e_ts["latency.ts"] --> n_src_2f_tester_2f_types_2e_ts["types.ts"]
    n_src_2f_tester_2f_upload_2e_ts["upload.ts"] --> n_src_2f_tester_2f_http_2d_client_2e_ts["http-client.ts"]
    n_src_2f_tester_2f_upload_2e_ts["upload.ts"] --> n_src_2f_tester_2f_pool_2e_ts["pool.ts"]
    n_src_2f_tester_2f_upload_2e_ts["upload.ts"] --> n_src_2f_tester_2f_types_2e_ts["types.ts"]
```

**Source map**

- `src/tester/` — `download.ts`, `http-client.ts`, `latency.ts`, `pool.ts`, `upload.ts`

## Public API

- `measureDownload` / `measureUpload` / `measureLatency` — run one full measurement phase and return results for the orchestrator.
- `runPool` / `worker` — concurrency helpers that fan out timed transfers.
- `timedDownload` / `timedUpload` — single-request transfer timers on the HTTP client path.
- `parseServerTiming` — extracts timing metadata from server responses when present.


- `measureDownload`
- `measureLatency`
- `measureUpload`
- `parseServerTiming`
- `runPool`
- `timedDownload`
- `timedUpload`
- `worker`

## How it fits

Only `runSpeedTest` calls into this package; dependents are `runSpeedTest` and `src/index.ts`. Changing any measure or pool behavior breaks the full CLI run. No tests are listed in context for this module.

**Used by (product)**

- `runSpeedTest`

**Blast radius** — about **2** dependent(s) may need review:

- `runSpeedTest`
- `src/index.ts`
