---
description: Entrypoint **latencyColor**. at `src/ui/theme.ts`. files `theme.ts`.
  1 caller(s), 3 dependent(s)
resource: src/ui/theme.ts
title: latencyColor
type: Entrypoint
x-callers:
- composeFrame
x-grounded-paths:
- src/ui/theme.ts
x-hotspot-score: 1.0
---

## What it is

`latencyColor` maps a latency value to a terminal color for live display. Open this entrypoint when latency color thresholds or palette mapping look wrong.

Defined in `src/ui/theme.ts`.

## How it works

Called only by `composeFrame`. Blast radius includes `composeFrame` and renderer `start`/`stop`. Pure presentation—no measurement side effects.

**Source map**

- `src/ui/` — `theme.ts`

## Public API

- `latencyColor` — choose a display color for a latency reading.

## How it fits

Used by live frame composition; recoloring here changes latency highlighting on every interactive run. No tests are listed in context.

**Used by (product)**

- `composeFrame`

**Blast radius** — about **3** dependent(s) may need review:

- `composeFrame`
- `start`
- `stop`
