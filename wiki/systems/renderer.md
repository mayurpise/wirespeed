---
description: 'Module **renderer**. at `src/ui/renderer.ts`. API: `Renderer`, `start`,
  `stop`, `update`. files `renderer.ts`. 1 caller(s), 1 dependent(s)'
resource: src/ui/renderer.ts
title: renderer
type: Module
x-callers:
- src/index.ts
x-grounded-paths:
- src/ui/renderer.ts
x-hotspot-score: 2.0
---

## What it is

`src/ui/renderer.ts` owns the live terminal render lifecycle: starting the display, updating it as the test progresses, and stopping cleanly at the end. Open this page when the screen does not refresh, freezes, or fails to restore the terminal after a run.

It is the runtime driver that layout composition feeds into.

## How it works

Public surface is the `Renderer` class with `start`, `stop`, and `update` methods. Callers are `runSpeedTest` and `src/index.ts`. Related modules are layout and components—the renderer does not measure network traffic; it paints composed frames.

**Source map**

- `src/ui/` — `renderer.ts`

## Public API

- `Renderer` — class holding terminal render state for a run.
- `start` / `update` / `stop` — begin live painting, refresh with new state, and tear down.


- `Renderer`
- `start`
- `stop`
- `update`

## How it fits

Used by the orchestrator and package entry; same pair is the blast radius. Lifecycle bugs affect every interactive CLI session. No tests are listed in context.

**Used by (product)**

- `src/index.ts`

**Blast radius** — about **1** dependent(s) may need review:

- `src/index.ts`

## See also

- [components](../systems/components.md)
- [layout](../systems/layout.md)
