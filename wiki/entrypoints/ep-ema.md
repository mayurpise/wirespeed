---
description: Entrypoint **ema**. at `src/stats/calculator.ts`. files `calculator.ts`.
  2 caller(s), 4 dependent(s)
resource: src/stats/calculator.ts
title: ema
type: Entrypoint
x-callers:
- measureDownload
- measureUpload
x-grounded-paths:
- src/stats/calculator.ts
x-hotspot-score: 3.0
---

## What it is

`ema` computes an exponential moving average over a sample series, used by download and upload measurement to smooth rates. Open this entrypoint when smoothed bandwidth trails raw samples incorrectly.

Pure calculator helper in `src/stats/calculator.ts`.

## How it works

Callers are `measureDownload` and `measureUpload`. No UI path—only phase math. Blast radius includes those measures plus `runSpeedTest` and `src/index.ts`.

**Source map**

- `src/stats/` — `calculator.ts`

## Public API

- `ema` — exponential moving average over numeric samples.

## How it fits

Both throughput measures depend on it; EMA bugs change how live rates evolve during transfer phases. No tests are listed in context.

**Used by (product)**

- `measureDownload`
- `measureUpload`

**Blast radius** — about **4** dependent(s) may need review:

- `measureDownload`
- `measureUpload`
- `runSpeedTest`
- `src/index.ts`
