---
description: Entrypoint **composeFrame**. at `src/ui/layout.ts`. files `layout.ts`.
  2 caller(s), 2 dependent(s)
resource: src/ui/layout.ts
title: composeFrame
type: Entrypoint
x-callers:
- start
- stop
x-grounded-paths:
- src/ui/layout.ts
x-hotspot-score: 4.0
---

## What it is

`composeFrame` builds the multi-line live terminal frame shown while a speed test is running. Open this entrypoint when in-progress UI structure or field placement is wrong.

Implemented in `src/ui/layout.ts` and driven by the renderer lifecycle.

## How it works

Callers are renderer `start` and `stop`, so each live paint and finalization goes through the same composition function. It pulls in components, theme, and unit formatters from related modules.

**Source map**

- `src/ui/` — `layout.ts`

## Public API

- `composeFrame` — assemble the live terminal frame from current test state.

## How it fits

Blast radius is `start` and `stop`. Frame bugs appear immediately in interactive runs. No tests are listed in context.

**Used by (product)**

- `start`
- `stop`

**Blast radius** — about **2** dependent(s) may need review:

- `start`
- `stop`
