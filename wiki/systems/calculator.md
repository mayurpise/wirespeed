---
description: 'Module **calculator**. at `src/stats/calculator.ts`. API: `computeAggregateBandwidth`,
  `computeJitter`, `computeMedianLatency`, `ema`. files `calculator.ts`. 3 caller(s),
  5 dependent(s)'
resource: src/stats/calculator.ts
title: calculator
type: Module
x-callers:
- measureDownload
- measureLatency
- measureUpload
x-grounded-paths:
- src/stats/calculator.ts
x-hotspot-score: 3.0
---

## What it is

`src/stats/calculator.ts` holds the numeric aggregates used by measurement phases: bandwidth aggregation, percentiles, exponential moving average, jitter, and median latency. Open this page when sample math—not unit labels or HTTP timing—is incorrect.

It is pure calculation with no I/O of its own.

## How it works

Public surface: `computeAggregateBandwidth`, `percentile`, `ema`, `computeJitter`, `computeMedianLatency`. Callers are the three measure functions; related modules are download, latency, and upload. Layout and formatters live elsewhere—this file only reduces sample series.

**Source map**

- `src/stats/` — `calculator.ts`

## Public API

- `computeAggregateBandwidth` — combine transfer samples into a bandwidth figure.
- `percentile` / `ema` — distribution and smoothed series helpers.
- `computeJitter` / `computeMedianLatency` — latency-side aggregates from sample lists.


- `computeAggregateBandwidth`
- `computeJitter`
- `computeMedianLatency`
- `ema`
- `percentile`

## How it fits

Used by `measureDownload`, `measureLatency`, and `measureUpload`; blast radius continues to `runSpeedTest` and `src/index.ts`. Wrong formulas rewrite headline numbers on every run. No tests are listed in context.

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
