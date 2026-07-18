---
description: Entrypoint **box**. at `src/ui/components.ts`. files `components.ts`.
  1 caller(s), 3 dependent(s)
resource: src/ui/components.ts
title: box
type: Entrypoint
x-callers:
- composeFrame
x-grounded-paths:
- src/ui/components.ts
x-hotspot-score: 2.0
---

## What it is

`box` is the terminal framing helper that draws a bordered multi-line region for live UI. Open this entrypoint when box borders or content framing look wrong inside composed frames.

It lives in `src/ui/components.ts` as a leaf widget used by layout.

## How it works

`composeFrame` is the direct caller; the function sits beside other components and has no measure dependencies. Blast radius reaches renderer `start`/`stop` through the live frame path.

**Source map**

- `src/ui/` — `components.ts`

## Public API

- `box` — wrap content in a terminal box for layout composition.

## How it fits

Called by `composeFrame`; dependents include `composeFrame`, `start`, and `stop`. Broken boxing misdraws live frames without changing measured values. No tests are listed in context.

**Used by (product)**

- `composeFrame`

**Blast radius** — about **3** dependent(s) may need review:

- `composeFrame`
- `start`
- `stop`
