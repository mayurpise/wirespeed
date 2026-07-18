---
description: 'Module **ui**. API: `Renderer`, `box`, `colors`, `composeFrame`. files
  `components.ts`, `layout.ts`, `renderer.ts`. 1 caller(s), 1 dependent(s)'
resource: ui
title: ui
type: Module
x-callers:
- src/index.ts
x-grounded-paths:
- src/ui/components.ts
- src/ui/layout.ts
- src/ui/renderer.ts
- src/ui/theme.ts
x-hotspot-score: 9.0
---

## What it is

`ui` is the terminal presentation layer for wirespeed: live frames during a run, final plain/JSON results, theme colors, and spinner/progress widgets. Open this page when the on-screen layout, colors, or spinner behavior needs to change—not when measurement math is wrong.

It is the second-hottest package and the only place that turns measurement progress into what the user sees in the terminal.

## How it works

The package is split across layout composition (`composeFrame`, `composeJson`, `composePlainResult`), components (`box`, `progressBar`, spinner helpers), theme tokens (`colors`, `symbols`, `unicode`, `latencyColor`), and a `Renderer` with `start` / `stop` / `update` lifecycle. Key files are `src/ui/components.ts`, `layout.ts`, `renderer.ts`, and `theme.ts`. The orchestrator’s `runSpeedTest` and the package entry `src/index.ts` drive the renderer and layout outputs.

```mermaid
flowchart LR
    n_src_2f_ui_2f_components_2e_ts["components.ts"] --> n_src_2f_ui_2f_theme_2e_ts["theme.ts"]
    n_src_2f_ui_2f_layout_2e_ts["layout.ts"] --> n_src_2f_ui_2f_components_2e_ts["components.ts"]
    n_src_2f_ui_2f_layout_2e_ts["layout.ts"] --> n_src_2f_ui_2f_theme_2e_ts["theme.ts"]
    n_src_2f_ui_2f_renderer_2e_ts["renderer.ts"] --> n_src_2f_ui_2f_components_2e_ts["components.ts"]
    n_src_2f_ui_2f_renderer_2e_ts["renderer.ts"] --> n_src_2f_ui_2f_layout_2e_ts["layout.ts"]
```

**Source map**

- `src/ui/` — `components.ts`, `layout.ts`, `renderer.ts`, `theme.ts`

## Public API

- `Renderer` — owns start/stop/update for live terminal painting.
- `composeFrame` / `composeJson` / `composePlainResult` — build live and final output strings.
- `box`, `progressBar`, `getSpinnerFrame`, `resetSpinner`, `stripAnsi`, `padRight` — layout and widget primitives.
- `colors`, `symbols`, `unicode`, `latencyColor`, `spinner`, `spinnerFrame` — theme and spinner state.


- `box`
- `colors`
- `composeFrame`
- `composeJson`
- `composePlainResult`
- `getSpinnerFrame`
- `latencyColor`
- `padRight`
- `progressBar`
- `Renderer`
- `resetSpinner`
- `spinner`
- `spinnerFrame`
- `start`
- `stop`
- `stripAnsi`
- `symbols`
- `unicode`
- `update`

## How it fits

Callers and blast radius are `runSpeedTest` and `src/index.ts`. Layout or theme changes surface immediately in every CLI run; renderer lifecycle bugs freeze or flicker the live display. No tests are listed in context.

**Used by (product)**

- `src/index.ts`

**Blast radius** — about **1** dependent(s) may need review:

- `src/index.ts`
