---
description: Entrypoint **stripAnsi**. at `src/ui/components.ts`. files `components.ts`.
  2 caller(s), 5 dependent(s)
resource: src/ui/components.ts
title: stripAnsi
type: Entrypoint
x-callers:
- box
- padRight
x-grounded-paths:
- src/ui/components.ts
x-hotspot-score: 2.0
---

## What it is

`stripAnsi` removes ANSI escape sequences from strings so width calculations and plain printing ignore color codes. Open this entrypoint when padding or box widths are wrong because of invisible escape sequences.

Lives in `src/ui/components.ts`.

## How it works

Callers are `box` and `padRight`; blast radius expands to those helpers plus `composeFrame` and renderer `start`/`stop`. Pure string utility.

**Source map**

- `src/ui/` — `components.ts`

## Public API

- `stripAnsi` — strip ANSI codes from a terminal string.

## How it fits

Layout primitives depend on it for correct visual width; bugs misalign columns and boxes. No tests are listed in context.

**Used by (product)**

- `box`
- `padRight`

**Blast radius** — about **5** dependent(s) may need review:

- `box`
- `composeFrame`
- `padRight`
- `start`
- `stop`
