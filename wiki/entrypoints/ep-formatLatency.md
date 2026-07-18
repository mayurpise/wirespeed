---
description: Entrypoint **formatLatency**. at `src/stats/units.ts`. files `units.ts`.
  2 caller(s), 5 dependent(s)
resource: src/stats/units.ts
title: formatLatency
type: Entrypoint
x-callers:
- composeFrame
- composePlainResult
x-grounded-paths:
- src/stats/units.ts
x-hotspot-score: 1.0
---

## What it is

`formatLatency` formats latency values into human-readable strings for live frames and plain results. Open this entrypoint when latency labels (ms units, precision) look wrong.

Lives in `src/stats/units.ts`.

## How it works

Callers are `composeFrame` and `composePlainResult`. Blast radius includes those composers plus `src/index.ts` and renderer `start`/`stop`.

**Source map**

- `src/stats/` — `units.ts`

## Public API

- `formatLatency` — string formatting for latency values.

## How it fits

Used by live and final human-readable composition paths. Formatter changes recolor every latency string the CLI prints. No tests are listed in context.

**Used by (product)**

- `composeFrame`
- `composePlainResult`

**Blast radius** — about **5** dependent(s) may need review:

- `composeFrame`
- `composePlainResult`
- `src/index.ts`
- `start`
- `stop`
