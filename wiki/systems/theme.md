---
description: 'Module **theme**. at `src/ui/theme.ts`. API: `colors`, `latencyColor`,
  `symbols`, `unicode`. files `theme.ts`. 1 caller(s), 3 dependent(s)'
resource: src/ui/theme.ts
title: theme
type: Module
x-callers:
- composeFrame
x-grounded-paths:
- src/ui/theme.ts
x-hotspot-score: 1.0
---

## What it is

`src/ui/theme.ts` holds terminal appearance tokens: color maps, latency color selection, and symbol/unicode glyphs used in frames. Open this page when colors or glyphs look wrong but layout structure is fine.

It is a leaf styling module for composeFrame.

## How it works

Exports `colors`, `latencyColor`, `symbols`, and `unicode`. The only listed caller is `composeFrame`; blast radius includes `composeFrame` plus renderer `start`/`stop`. Related module is layout. No measurement logic lives here.

**Source map**

- `src/ui/` — `theme.ts`

## Public API

- `colors` — palette tokens for terminal styling.
- `latencyColor` — map latency values to display colors.
- `symbols` / `unicode` — glyph sets used in frames and widgets.


- `colors`
- `latencyColor`
- `symbols`
- `unicode`

## How it fits

Only `composeFrame` calls it directly; dependents also include `start` and `stop` via the live path. Theme edits recolor every live and finalized frame. No tests are listed in context.

**Used by (product)**

- `composeFrame`

**Blast radius** — about **3** dependent(s) may need review:

- `composeFrame`
- `start`
- `stop`

## See also

- [layout](../systems/layout.md)
