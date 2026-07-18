---
description: Entrypoint **measureUpload**. at `src/tester/upload.ts`. files `upload.ts`.
  1 caller(s), 2 dependent(s)
resource: src/tester/upload.ts
title: measureUpload
type: Entrypoint
x-callers:
- runSpeedTest
x-grounded-paths:
- src/tester/upload.ts
x-hotspot-score: 3.0
---

## What it is

`measureUpload` is the phase entrypoint that runs a full upload measurement and returns its result to the orchestrator. Open this entrypoint when the upload phase fails or returns bad numbers.

Resource is `src/tester/upload.ts`.

## How it works

Only `runSpeedTest` calls it. Structure mirrors download: pool concurrency, timed uploads, and stats aggregation underneath.

**Source map**

- `src/tester/` — `upload.ts`

## Public API

- `measureUpload` — execute the upload measurement phase.

## How it fits

Caller is `runSpeedTest`; blast radius includes `runSpeedTest` and `src/index.ts`. No tests are listed in context.

**Used by (product)**

- `runSpeedTest`

**Blast radius** — about **2** dependent(s) may need review:

- `runSpeedTest`
- `src/index.ts`
