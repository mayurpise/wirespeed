---
description: 'Module **pool**. at `src/tester/pool.ts`. API: `runPool`, `worker`.
  files `pool.ts`. 3 caller(s), 5 dependent(s)'
resource: src/tester/pool.ts
title: pool
type: Module
x-callers:
- measureDownload
- measureLatency
- measureUpload
x-grounded-paths:
- src/tester/pool.ts
x-hotspot-score: 2.0
---

## What it is

`src/tester/pool.ts` runs concurrent measurement workers so download, upload, and latency phases can fan out work instead of serializing every request. Open this page when concurrency, worker lifecycle, or pool sizing is the problem.

It is shared infrastructure under all three measure modules.

## How it works

Exports `runPool` and `worker`. Callers are `measureDownload`, `measureLatency`, and `measureUpload`; related pages are those three measure modules. The pool does not own HTTP itself—it schedules workers that the measures supply.

**Source map**

- `src/tester/` — `pool.ts`

## Public API

- `runPool` — drive a concurrent set of workers to completion for a phase.
- `worker` — unit of work executed inside the pool.


- `runPool`
- `worker`

## How it fits

All three measures depend on it; blast radius includes those measures plus `runSpeedTest` and `src/index.ts`. Pool bugs show up as under-utilized bandwidth or flaky multi-connection phases. No tests are listed in context.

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
