---
description: 'Module **download**. at `src/tester/download.ts`. API: `measureDownload`.
  files `download.ts`. 1 caller(s), 2 dependent(s)'
resource: src/tester/download.ts
title: download
type: Module
x-callers:
- runSpeedTest
x-grounded-paths:
- src/tester/download.ts
x-hotspot-score: 3.0
---

## What it is

`src/tester/download.ts` implements the download measurement phase: how wirespeed loads data from the server and turns transfer timing into a download result. Open this page when download Mbps is wrong or download concurrency/timing needs tuning.

It is the download half of the tester package’s measure trio.

## How it works

Public surface is a single function, `measureDownload`. Related modules are pool, http-client, calculator, units, and the orchestrator that invokes it. Internally it relies on pooled timed downloads and stats conversion rather than reimplementing HTTP or formatting.

**Source map**

- `src/tester/` — `download.ts`

## Public API

- `measureDownload` — runs the download phase and returns the measured result for `runSpeedTest`.


- `measureDownload`

## How it fits

Only `runSpeedTest` calls it; dependents are `runSpeedTest` and `src/index.ts`. Failures here break the download phase of every CLI run. No tests are listed in context.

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
