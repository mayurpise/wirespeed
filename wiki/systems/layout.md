---
description: 'Module **layout**. at `src/ui/layout.ts`. API: `composeFrame`, `composeJson`,
  `composePlainResult`, `padRight`. files `layout.ts`. 3 caller(s), 3 dependent(s)'
resource: src/ui/layout.ts
title: layout
type: Module
x-callers:
- src/index.ts
- start
- stop
x-grounded-paths:
- src/ui/layout.ts
x-hotspot-score: 4.0
---

## What it is

`src/ui/layout.ts` composes the terminal frames and final result payloads: live multi-line frames, JSON output, and plain-text results. Open this page when the structure of what is printed (not the measurement values themselves) needs to change.

It is the composition layer between theme/components and the renderer lifecycle.

## How it works

Exports `composeFrame` for live UI, `composeJson` and `composePlainResult` for final outputs, and `padRight` for alignment. It depends on components, theme, and units (related modules). Callers are the package entry `src/index.ts` and the renderer’s `start`/`stop` path that refresh or finalize display.

**Source map**

- `src/ui/` — `layout.ts`

## Public API

- `composeFrame` — builds the live multi-line terminal frame during a run.
- `composeJson` / `composePlainResult` — serialize final results for machine- or human-readable output.
- `padRight` — column alignment helper for fixed-width layout.


- `composeFrame`
- `composeJson`
- `composePlainResult`
- `padRight`

## How it fits

Used by `src/index.ts` and renderer `start`/`stop`; same set is the blast radius. Frame composition bugs show up as misaligned or incomplete live UI and bad final summaries. No tests are listed in context.

**Used by (product)**

- `src/index.ts`
- `start`
- `stop`

**Blast radius** — about **3** dependent(s) may need review:

- `src/index.ts`
- `start`
- `stop`

## See also

- [components](../systems/components.md)
- [renderer](../systems/renderer.md)
- [theme](../systems/theme.md)
- [units](../systems/units.md)
