---
description: Entrypoint **getSpinnerFrame**. at `src/ui/components.ts`. files `components.ts`.
  1 caller(s), 3 dependent(s)
resource: src/ui/components.ts
title: getSpinnerFrame
type: Entrypoint
x-callers:
- composeFrame
x-grounded-paths:
- src/ui/components.ts
x-hotspot-score: 2.0
---

## What it is

`getSpinnerFrame` returns the current spinner glyph frame for the live terminal UI. Open this entrypoint when the spinner freezes, skips, or shows the wrong character.

Implemented in `src/ui/components.ts` as part of spinner state.

## How it works

Called by `composeFrame` each paint. Blast radius reaches `composeFrame` and renderer `start`/`stop`. Pair with `resetSpinner` for lifecycle.

**Source map**

- `src/ui/` — `components.ts`

## Public API

- `getSpinnerFrame` — advance/read the current spinner frame string.

## How it fits

Only `composeFrame` calls it; dependents include live render lifecycle. No tests are listed in context.

**Used by (product)**

- `composeFrame`

**Blast radius** — about **3** dependent(s) may need review:

- `composeFrame`
- `start`
- `stop`
