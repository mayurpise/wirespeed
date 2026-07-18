---
description: Entrypoint **runSpeedTest**. at `src/orchestrator.ts`. files `orchestrator.ts`.
  1 caller(s), 1 dependent(s)
resource: src/orchestrator.ts
title: runSpeedTest
type: Entrypoint
x-callers:
- src/index.ts
x-grounded-paths:
- src/orchestrator.ts
x-hotspot-score: 3.0
---

## What it is

`runSpeedTest` is the top-level entrypoint that sequences a complete speed test for the CLI. Open this entrypoint to understand full-run order or to change phase orchestration.

Implemented in `src/orchestrator.ts`.

## How it works

Only `src/index.ts` calls it. It is the application conductor over meta, measures, and renderer rather than a measurement primitive itself.

**Source map**

- `src/` — `orchestrator.ts`

## Public API

- `runSpeedTest` — run the full speed-test pipeline and return results.

## How it fits

Caller and blast radius are `src/index.ts`. Changes rewrite the entire product path. No tests are listed in context.

**Used by (product)**

- `src/index.ts`

**Blast radius** — about **1** dependent(s) may need review:

- `src/index.ts`
