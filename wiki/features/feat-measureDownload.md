---
description: Feature **measureDownload**. at `src/tester/download.ts`. files `download.ts`.
  1 caller(s), 2 dependent(s)
resource: src/tester/download.ts
title: measureDownload
type: Feature
x-callers:
- runSpeedTest
x-grounded-paths:
- src/tester/download.ts
x-hotspot-score: 3.0
---

## What it is

The `measureDownload` feature is the product capability that measures download throughput during a speed test. Open this page when the download phase of the product is in scope, as opposed to low-level HTTP client details.

It is implemented in `src/tester/download.ts` and invoked from the full run.

## How it works

Feature behavior is the `measureDownload` phase entry. `runSpeedTest` is the only caller; pool, http-client, and stats modules support it underneath. No separate feature module exists beyond the download file.

**Source map**

- `src/tester/` — `download.ts`

## Public API

Feature surface is `measureDownload` at `src/tester/download.ts`.

## How it fits

Caller and primary dependent is `runSpeedTest`, with blast radius also including `src/index.ts`. Failures break the download leg of every CLI run. No tests are listed in context.

**Used by (product)**

- `runSpeedTest`

**Blast radius** — about **2** dependent(s) may need review:

- `runSpeedTest`
- `src/index.ts`
