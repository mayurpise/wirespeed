---
description: 'Module **meta**. at `src/meta.ts`. API: `COLO_CITIES`, `fetchServerMeta`.
  files `meta.ts`. 1 caller(s), 2 dependent(s)'
resource: src/meta.ts
title: meta
type: Module
x-callers:
- runSpeedTest
x-grounded-paths:
- src/meta.ts
x-hotspot-score: 4.0
---

## What it is

`src/meta.ts` resolves server and colo metadata for a run—city labels and related server info used when presenting where the test is hitting. Open this page when colo naming or server-meta fetch behavior needs to change.

It is a small, single-file module with one fetch entrypoint and a city lookup table.

## How it works

Public surface is `fetchServerMeta` plus the `COLO_CITIES` map. The orchestrator’s `runSpeedTest` is the only caller; related page is the orchestrator module. There are no child modules—everything lives in `src/meta.ts`.

**Source map**

- `src/` — `meta.ts`

## Public API

- `fetchServerMeta` — loads server/colo metadata for the current test target.
- `COLO_CITIES` — static mapping of colo identifiers to city names for display.


- `COLO_CITIES`
- `fetchServerMeta`

## How it fits

Only `runSpeedTest` uses this module; dependents are `runSpeedTest` and `src/index.ts`. Broken meta fetch degrades location labeling on a full run without stopping measurement itself. No tests are listed in context.

**Used by (product)**

- `runSpeedTest`

**Blast radius** — about **2** dependent(s) may need review:

- `runSpeedTest`
- `src/index.ts`

## See also

- [orchestrator](../systems/orchestrator.md)
