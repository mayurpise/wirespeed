---
description: Entrypoint **resetSpinner**. at `src/ui/components.ts`. files `components.ts`.
  1 caller(s), 1 dependent(s)
resource: src/ui/components.ts
title: resetSpinner
type: Entrypoint
x-callers:
- start
x-grounded-paths:
- src/ui/components.ts
x-hotspot-score: 2.0
---

## What it is

`resetSpinner` resets spinner animation state so a new live render starts from a known frame. Open this entrypoint when spinners resume mid-cycle after restart or show stale frames.

Lives in `src/ui/components.ts`.

## How it works

Called by renderer `start`. Blast radius is limited to `start` in context—lifecycle setup rather than every paint. Pairs with `getSpinnerFrame` for animation.

**Source map**

- `src/ui/` — `components.ts`

## Public API

- `resetSpinner` — clear spinner state before a new render session.

## How it fits

Only `start` calls it; wrong reset leaves leftover spinner state across runs. No tests are listed in context.

**Used by (product)**

- `start`

**Blast radius** — about **1** dependent(s) may need review:

- `start`
