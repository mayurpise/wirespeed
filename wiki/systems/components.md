---
description: 'Module **components**. at `src/ui/components.ts`. API: `box`, `getSpinnerFrame`,
  `progressBar`, `resetSpinner`. files `components.ts`. 3 caller(s), 4 dependent(s)'
resource: src/ui/components.ts
title: components
type: Module
x-callers:
- composeFrame
- padRight
- start
x-grounded-paths:
- src/ui/components.ts
x-hotspot-score: 2.0
---

## What it is

`src/ui/components.ts` provides terminal widgets used to build frames: boxes, progress bars, spinner frames, and ANSI stripping. Open this page when a visual primitive is wrong, not when overall page layout composition is the issue.

These are leaf UI helpers consumed by layout and the renderer start path.

## How it works

Public surface: `box`, `progressBar`, `getSpinnerFrame`, `resetSpinner`, `stripAnsi`, plus `spinner` / `spinnerFrame` state. Callers are `composeFrame`, `padRight`, and `start`; related modules are layout and renderer. Theme colors live in theme.ts, not here.

**Source map**

- `src/ui/` — `components.ts`

## Public API

- `box` — framed multi-line region for terminal layout.
- `progressBar` — bar widget for phase progress.
- `getSpinnerFrame` / `resetSpinner` / `spinner` / `spinnerFrame` — animated spinner state and frames.
- `stripAnsi` — remove ANSI sequences when measuring or printing plain width.


- `box`
- `getSpinnerFrame`
- `progressBar`
- `resetSpinner`
- `spinner`
- `spinnerFrame`
- `stripAnsi`

## How it fits

Used by frame composition and renderer start; blast radius includes `composeFrame`, `padRight`, `start`, and `stop`. Widget bugs misdraw live UI without changing measured numbers. No tests are listed in context.

**Used by (product)**

- `composeFrame`
- `padRight`
- `start`

**Blast radius** — about **4** dependent(s) may need review:

- `composeFrame`
- `padRight`
- `start`
- `stop`

## See also

- [layout](../systems/layout.md)
- [renderer](../systems/renderer.md)
