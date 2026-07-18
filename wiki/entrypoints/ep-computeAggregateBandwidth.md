---
description: Entrypoint **computeAggregateBandwidth**. at `src/stats/calculator.ts`.
  files `calculator.ts`. 2 caller(s), 4 dependent(s)
resource: src/stats/calculator.ts
title: computeAggregateBandwidth
type: Entrypoint
x-callers:
- measureDownload
- measureUpload
x-grounded-paths:
- src/stats/calculator.ts
x-hotspot-score: 3.0
---

## What it is

`computeAggregateBandwidth` reduces a set of transfer samples into a single bandwidth figure for download and upload phases. Open this entrypoint when aggregated Mbps looks wrong despite sane individual samples.

It is a calculator helper in `src/stats/calculator.ts`.

## How it works

Callers are `measureDownload` and `measureUpload`. Pure math—no I/O. Blast radius extends through those measures to `runSpeedTest` and `src/index.ts`.

**Source map**

- `src/stats/` — `calculator.ts`

## Public API

- `computeAggregateBandwidth` — aggregate sample bandwidth into one rate.

## How it fits

Both throughput measures depend on it; formula changes rewrite headline download and upload numbers. No tests are listed in context.

**Used by (product)**

- `measureDownload`
- `measureUpload`

**Blast radius** — about **4** dependent(s) may need review:

- `measureDownload`
- `measureUpload`
- `runSpeedTest`
- `src/index.ts`
