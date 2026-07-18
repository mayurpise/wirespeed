---
description: Entrypoint **composePlainResult**. at `src/ui/layout.ts`. files `layout.ts`.
  1 caller(s), 1 dependent(s)
resource: src/ui/layout.ts
title: composePlainResult
type: Entrypoint
x-callers:
- src/index.ts
x-grounded-paths:
- src/ui/layout.ts
x-hotspot-score: 4.0
---

## What it is

`composePlainResult` formats the final human-readable speed-test summary after a run completes. Open this entrypoint when the plain-text final report is wrong but live frames look fine.

Implemented in `src/ui/layout.ts` alongside JSON and live composition.

## How it works

Called only from `src/index.ts` for non-JSON final output. Uses unit formatters for speeds and latencies rather than remeasuring.

**Source map**

- `src/ui/` — `layout.ts`

## Public API

- `composePlainResult` — build the final plain-text result string.

## How it fits

Caller and blast radius are `src/index.ts`. Edits change end-of-run text without touching live UI. No tests are listed in context.

**Used by (product)**

- `src/index.ts`

**Blast radius** — about **1** dependent(s) may need review:

- `src/index.ts`
