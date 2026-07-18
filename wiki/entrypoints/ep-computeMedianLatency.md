---
description: Entrypoint **computeMedianLatency**. at `src/stats/calculator.ts`. files
  `calculator.ts`. 1 caller(s), 3 dependent(s)
resource: src/stats/calculator.ts
title: computeMedianLatency
type: Entrypoint
x-callers:
- measureLatency
x-grounded-paths:
- src/stats/calculator.ts
x-hotspot-score: 3.0
---

## What it is

`computeMedianLatency` reduces latency samples to a median value for reporting. Open this entrypoint when median latency disagrees with the sample series.

It sits in `src/stats/calculator.ts` and is used only by the latency phase.

## How it works

Caller is `measureLatency`. Internally it sits above lower helpers such as percentile on the calculator surface. Blast radius includes the latency phase and full run entrypoints.

**Source map**

- `src/stats/` — `calculator.ts`

## Public API

- `computeMedianLatency` — median of a latency sample list.

## How it fits

Used only by `measureLatency`; dependents include `measureLatency`, `runSpeedTest`, and `src/index.ts`. No tests are listed in context.

**Used by (product)**

- `measureLatency`

**Blast radius** — about **3** dependent(s) may need review:

- `measureLatency`
- `runSpeedTest`
- `src/index.ts`
