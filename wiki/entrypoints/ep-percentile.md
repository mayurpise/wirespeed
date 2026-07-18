---
description: Entrypoint **percentile**. at `src/stats/calculator.ts`. files `calculator.ts`.
  1 caller(s), 3 dependent(s)
resource: src/stats/calculator.ts
title: percentile
type: Entrypoint
x-callers:
- computeMedianLatency
x-grounded-paths:
- src/stats/calculator.ts
x-hotspot-score: 3.0
---

## What it is

`percentile` computes a percentile from a numeric sample list. Open this entrypoint when median or other percentile-based latency stats look wrong at the sample-reduction layer.

Lives in `src/stats/calculator.ts` as a low-level helper.

## How it works

Caller is `computeMedianLatency`; blast radius extends through that helper to `measureLatency` and `runSpeedTest`. No direct UI callers.

**Source map**

- `src/stats/` — `calculator.ts`

## Public API

- `percentile` — select a percentile value from a sample series.

## How it fits

Used by median latency computation; bugs here skew latency medians and anything built on them. No tests are listed in context.

**Used by (product)**

- `computeMedianLatency`

**Blast radius** — about **3** dependent(s) may need review:

- `computeMedianLatency`
- `measureLatency`
- `runSpeedTest`
