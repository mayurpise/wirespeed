---
description: Entrypoint **measureLatency**. at `src/tester/latency.ts`. files `latency.ts`.
  1 caller(s), 2 dependent(s)
resource: src/tester/latency.ts
title: measureLatency
type: Entrypoint
x-callers:
- runSpeedTest
x-grounded-paths:
- src/tester/latency.ts
x-hotspot-score: 2.0
---

## What it is

`measureLatency` is the phase entrypoint that samples network latency and returns the latency result to the orchestrator. Open this entrypoint when the latency phase fails or reports bad medians/jitter upstream.

Resource is `src/tester/latency.ts`.

## How it works

Only `runSpeedTest` calls it. It relies on pool, http-client, and calculator helpers internally. Blast radius is the full run through `src/index.ts`.

**Source map**

- `src/tester/` — `latency.ts`

## Public API

- `measureLatency` — execute the latency measurement phase.

## How it fits

Sole caller is `runSpeedTest`; dependents are `runSpeedTest` and `src/index.ts`. No tests are listed in context.

**Used by (product)**

- `runSpeedTest`

**Blast radius** — about **2** dependent(s) may need review:

- `runSpeedTest`
- `src/index.ts`
