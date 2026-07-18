---
description: Feature **measureLatency**. at `src/tester/latency.ts`. files `latency.ts`.
  1 caller(s), 2 dependent(s)
resource: src/tester/latency.ts
title: measureLatency
type: Feature
x-callers:
- runSpeedTest
x-grounded-paths:
- src/tester/latency.ts
x-hotspot-score: 2.0
---

## What it is

The `measureLatency` feature is the product capability that measures network latency during a speed test. Open this page when latency results or the latency phase order in a run are the concern.

It is implemented in `src/tester/latency.ts` and invoked from `runSpeedTest`.

## How it works

Feature behavior is the `measureLatency` phase entry. The orchestrator is the sole caller; pool, http-client, and calculator support sample collection and aggregation underneath.

**Source map**

- `src/tester/` — `latency.ts`

## Public API

Feature surface is `measureLatency` at `src/tester/latency.ts`.

## How it fits

Caller is `runSpeedTest`; blast radius includes `runSpeedTest` and `src/index.ts`. Latency-phase changes do not by themselves alter download/upload math. No tests are listed in context.

**Used by (product)**

- `runSpeedTest`

**Blast radius** — about **2** dependent(s) may need review:

- `runSpeedTest`
- `src/index.ts`
