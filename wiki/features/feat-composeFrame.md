---
description: Feature **composeFrame**. at `src/ui/layout.ts`. files `layout.ts`. 2
  caller(s), 2 dependent(s)
resource: src/ui/layout.ts
title: composeFrame
type: Feature
x-callers:
- start
- stop
x-grounded-paths:
- src/ui/layout.ts
x-hotspot-score: 4.0
---

## What it is

The `composeFrame` feature is the live terminal layout path: it turns current test state into the multi-line frame shown while a speed test is running. Open this page when the in-progress UI structure is wrong, not when JSON or plain final results need work.

It is implemented in `src/ui/layout.ts` and driven by the renderer lifecycle.

## How it works

There is no separate feature package—behavior lives in layout’s `composeFrame`. The renderer’s `start` and `stop` call into it so each paint cycle (and finalization) uses the same composition path. Related collaborators are components, theme, and units under the ui/stats packages.

**Source map**

- `src/ui/` — `layout.ts`

## Public API

Public surface for this feature is the `composeFrame` composition entry in `src/ui/layout.ts`. Other layout exports (JSON/plain) are adjacent but not this feature’s focus.

## How it fits

Callers and blast radius are renderer `start` and `stop`. Changing frame composition immediately affects every live update during a run. No tests are listed in context.

**Used by (product)**

- `start`
- `stop`

**Blast radius** — about **2** dependent(s) may need review:

- `start`
- `stop`
