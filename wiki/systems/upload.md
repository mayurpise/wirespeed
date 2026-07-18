---
description: 'Module **upload**. at `src/tester/upload.ts`. API: `measureUpload`.
  files `upload.ts`. 1 caller(s), 2 dependent(s)'
resource: src/tester/upload.ts
title: upload
type: Module
x-callers:
- runSpeedTest
x-grounded-paths:
- src/tester/upload.ts
x-hotspot-score: 3.0
---

## What it is

`src/tester/upload.ts` implements the upload measurement phase: pushing data to the server and converting transfer timing into an upload result. Open this page when upload Mbps is wrong or upload payload/concurrency behavior needs to change.

It mirrors download on the outbound path of the tester package.

## How it works

Public surface is `measureUpload` alone. Related modules are pool, http-client, calculator, units, and the orchestrator. Timed uploads and shared stats utilities do the heavy lifting; this file owns the phase workflow.

**Source map**

- `src/tester/` — `upload.ts`

## Public API

- `measureUpload` — runs the upload phase and returns the measured result for `runSpeedTest`.


- `measureUpload`

## How it fits

Only `runSpeedTest` calls it; blast radius is `runSpeedTest` and `src/index.ts`. Changes here affect only the upload phase of the full run. No tests are listed in context.

**Used by (product)**

- `runSpeedTest`

**Blast radius** — about **2** dependent(s) may need review:

- `runSpeedTest`
- `src/index.ts`

## See also

- [calculator](../systems/calculator.md)
- [http-client](../systems/http-client.md)
- [orchestrator](../systems/orchestrator.md)
- [pool](../systems/pool.md)
- [units](../systems/units.md)
