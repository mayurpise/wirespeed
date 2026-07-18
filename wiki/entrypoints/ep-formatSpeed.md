---
description: Entrypoint **formatSpeed**. at `src/stats/units.ts`. files `units.ts`.
  2 caller(s), 5 dependent(s)
resource: src/stats/units.ts
title: formatSpeed
type: Entrypoint
x-callers:
- composeFrame
- composePlainResult
x-grounded-paths:
- src/stats/units.ts
x-hotspot-score: 1.0
---

## What it is

`formatSpeed` formats throughput values into human-readable speed strings for live frames and plain results. Open this entrypoint when Mbps/Gbps labels or precision look wrong.

Lives in `src/stats/units.ts` beside other formatters.

## How it works

Callers are `composeFrame` and `composePlainResult`. Blast radius includes those paths plus `src/index.ts` and renderer `start`/`stop`. Measurement math stays in calculator; this is display only.

**Source map**

- `src/stats/` — `units.ts`

## Public API

- `formatSpeed` — string formatting for throughput speeds.

## How it fits

Used by live frame and plain result composition. Changes rewrite every speed label without altering raw rates. No tests are listed in context.

**Used by (product)**

- `composeFrame`
- `composePlainResult`

**Blast radius** — about **5** dependent(s) may need review:

- `composeFrame`
- `composePlainResult`
- `src/index.ts`
- `start`
- `stop`
