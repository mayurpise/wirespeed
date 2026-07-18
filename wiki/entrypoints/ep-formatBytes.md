---
description: Entrypoint **formatBytes**. at `src/stats/units.ts`. files `units.ts`.
  0 caller(s), 0 dependent(s)
resource: src/stats/units.ts
title: formatBytes
type: Entrypoint
x-callers: []
x-grounded-paths:
- src/stats/units.ts
x-hotspot-score: 1.0
---

## What it is

`formatBytes` turns a byte count into a human-readable size string for display. Open this entrypoint when byte labels (KB/MB/etc.) look wrong.

It is a pure formatter in `src/stats/units.ts`.

## How it works

Context lists no callers for this entrypoint—it is a leaf on the units surface, available for layout and measures even if the graph currently shows no direct call edges. Related siblings are speed and latency formatters in the same file.

**Source map**

- `src/stats/` — `units.ts`

## Public API

- `formatBytes` — human-readable byte-count formatting.

## How it fits

No callers or blast-radius entries are listed in context; treat it as an untested leaf formatter whose consumers are not currently edge-linked in the graph.
