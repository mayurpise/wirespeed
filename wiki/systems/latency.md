---
description: 'Module **latency**. at `src/tester/latency.ts`. API: `measureLatency`.
  files `latency.ts`. 1 caller(s), 2 dependent(s)'
resource: src/tester/latency.ts
title: latency
type: Module
x-callers:
- runSpeedTest
x-grounded-paths:
- src/tester/latency.ts
x-hotspot-score: 2.0
---

## What it is

`src/tester/latency.ts` implements the latency measurement phase: sampling round-trip delay and producing the latency result the orchestrator and UI display. Open this page when latency, jitter inputs, or median latency feel wrong at the phase level.

It is the third measure alongside download and upload.

## How it works

Public surface is `measureLatency` only. Related modules are pool, http-client, calculator, and the orchestrator that sequences the phase. Latency samples feed calculator helpers rather than formatting directly in this file.

**Source map**

- `src/tester/` — `latency.ts`

## Public API

- `measureLatency` — runs the latency phase and returns results for `runSpeedTest`.


- `measureLatency`

## How it fits

Only `runSpeedTest` calls it; dependents are `runSpeedTest` and `src/index.ts`. Changes affect the latency portion of every full run. No tests are listed in context.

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
