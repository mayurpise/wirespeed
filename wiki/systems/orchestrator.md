---
description: 'Module **orchestrator**. at `src/orchestrator.ts`. API: `runSpeedTest`.
  files `orchestrator.ts`. 1 caller(s), 1 dependent(s)'
resource: src/orchestrator.ts
title: orchestrator
type: Module
x-callers:
- src/index.ts
x-grounded-paths:
- src/orchestrator.ts
x-hotspot-score: 3.0
---

## What it is

`src/orchestrator.ts` sequences a full speed test: server meta, latency, download, upload, and UI rendering through a single `runSpeedTest` entry. Open this page to understand the end-to-end run order or to add/remove a phase of the CLI test.

It is the application-level conductor; measurement and UI stay in their packages.

## How it works

The only public export is `runSpeedTest`. Related modules are meta, download, latency, upload, and renderer—matching the orchestrator’s dependency edges into those files. The package entry `src/index.ts` is the sole caller, so CLI startup funnels here.

**Source map**

- `src/` — `orchestrator.ts`

## Public API

- `runSpeedTest` — full pipeline: resolve meta, measure latency/download/upload, drive the renderer, and return results for the entrypoint.


- `runSpeedTest`

## How it fits

Called only from `src/index.ts`; blast radius is the same. Changing phase order or error handling here rewrites the whole CLI experience. No tests are listed in context.

**Used by (product)**

- `src/index.ts`

**Blast radius** — about **1** dependent(s) may need review:

- `src/index.ts`

## See also

- [download](../systems/download.md)
- [latency](../systems/latency.md)
- [meta](../systems/meta.md)
- [upload](../systems/upload.md)
