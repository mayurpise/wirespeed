---
description: Entrypoint **progressBar**. at `src/ui/components.ts`. files `components.ts`.
  1 caller(s), 3 dependent(s)
resource: src/ui/components.ts
title: progressBar
type: Entrypoint
x-callers:
- composeFrame
x-grounded-paths:
- src/ui/components.ts
x-hotspot-score: 2.0
---

## What it is

`progressBar` draws a terminal progress bar widget for live phase progress. Open this entrypoint when the bar width, fill, or empty segments look wrong.

Implemented in `src/ui/components.ts`.

## How it works

Called by `composeFrame` during live paints. Blast radius includes `composeFrame` and renderer `start`/`stop`. Presentation only—no measurement math.

**Source map**

- `src/ui/` — `components.ts`

## Public API

- `progressBar` — render a progress bar string for the current phase progress.

## How it fits

Used only via frame composition; bar bugs misdraw progress without changing rates. No tests are listed in context.

**Used by (product)**

- `composeFrame`

**Blast radius** — about **3** dependent(s) may need review:

- `composeFrame`
- `start`
- `stop`
