---
description: Feature **measureUpload**. at `src/tester/upload.ts`. files `upload.ts`.
  1 caller(s), 2 dependent(s)
resource: src/tester/upload.ts
title: measureUpload
type: Feature
x-callers:
- runSpeedTest
x-grounded-paths:
- src/tester/upload.ts
x-hotspot-score: 3.0
---

## What it is

The `measureUpload` feature is the product capability that measures upload throughput during a speed test. Open this page when the upload phase of the product is in scope.

It is implemented in `src/tester/upload.ts` and driven by the orchestrator.

## How it works

Feature behavior is the `measureUpload` phase entry. Only `runSpeedTest` calls it; supporting machinery is pool, http-client, and stats. Structure mirrors the download feature on the outbound path.

**Source map**

- `src/tester/` — `upload.ts`

## Public API

Feature surface is `measureUpload` at `src/tester/upload.ts`.

## How it fits

Caller is `runSpeedTest`; blast radius is `runSpeedTest` and `src/index.ts`. Changes affect only the upload leg of the full run. No tests are listed in context.

**Used by (product)**

- `runSpeedTest`

**Blast radius** — about **2** dependent(s) may need review:

- `runSpeedTest`
- `src/index.ts`
