---
description: Entrypoint **fetchServerMeta**. at `src/meta.ts`. files `meta.ts`. 1
  caller(s), 2 dependent(s)
resource: src/meta.ts
title: fetchServerMeta
type: Entrypoint
x-callers:
- runSpeedTest
x-grounded-paths:
- src/meta.ts
x-hotspot-score: 4.0
---

## What it is

`fetchServerMeta` loads server and colo metadata for the current speed-test target. Open this entrypoint when location or server labels on a run are wrong or missing.

Implemented in `src/meta.ts` and invoked early in the full pipeline.

## How it works

Only `runSpeedTest` calls it; the orchestrator sequences meta before or alongside measures. Blast radius is the full run path through `src/index.ts`.

**Source map**

- `src/` — `meta.ts`

## Public API

- `fetchServerMeta` — retrieve server/colo metadata for display and run context.

## How it fits

Sole caller is `runSpeedTest`; dependents are `runSpeedTest` and `src/index.ts`. Meta failures degrade labeling more than raw throughput math. No tests are listed in context.

**Used by (product)**

- `runSpeedTest`

**Blast radius** — about **2** dependent(s) may need review:

- `runSpeedTest`
- `src/index.ts`
