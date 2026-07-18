---
description: Entrypoint **runPool**. at `src/tester/pool.ts`. files `pool.ts`. 3 caller(s),
  5 dependent(s)
resource: src/tester/pool.ts
title: runPool
type: Entrypoint
x-callers:
- measureDownload
- measureLatency
- measureUpload
x-grounded-paths:
- src/tester/pool.ts
x-hotspot-score: 2.0
---

## What it is

`runPool` executes a concurrent worker pool for measurement phases so multiple timed transfers can run together. Open this entrypoint when concurrency, completion, or worker fan-out is wrong.

Resource is `src/tester/pool.ts`.

## How it works

Callers are all three measures: `measureDownload`, `measureLatency`, and `measureUpload`. Blast radius includes those measures plus `runSpeedTest` and `src/index.ts`.

**Source map**

- `src/tester/` — `pool.ts`

## Public API

- `runPool` — run workers concurrently to completion for a measurement phase.

## How it fits

Shared by every measure phase; pool bugs affect download, upload, and latency concurrency. No tests are listed in context.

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
