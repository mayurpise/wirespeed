---
description: Entrypoint **computeJitter**. at `src/stats/calculator.ts`. files `calculator.ts`.
  1 caller(s), 3 dependent(s)
resource: src/stats/calculator.ts
title: computeJitter
type: Entrypoint
x-callers:
- measureLatency
x-grounded-paths:
- src/stats/calculator.ts
x-hotspot-score: 3.0
---

## What it is

`computeJitter` derives jitter from latency samples for the latency measurement phase. Open this entrypoint when jitter is wrong but raw latency samples look fine.

Lives in `src/stats/calculator.ts` as latency-side math.

## How it works

Only `measureLatency` calls it. Result flows up through the latency phase into the full run. No download/upload callers.

**Source map**

- `src/stats/` — `calculator.ts`

## Public API

- `computeJitter` — compute jitter from a latency sample series.

## How it fits

Caller is `measureLatency`; blast radius includes `measureLatency`, `runSpeedTest`, and `src/index.ts`. No tests are listed in context.

**Used by (product)**

- `measureLatency`

**Blast radius** — about **3** dependent(s) may need review:

- `measureLatency`
- `runSpeedTest`
- `src/index.ts`
