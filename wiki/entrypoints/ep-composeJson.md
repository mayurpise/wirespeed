---
description: Entrypoint **composeJson**. at `src/ui/layout.ts`. files `layout.ts`.
  1 caller(s), 1 dependent(s)
resource: src/ui/layout.ts
title: composeJson
type: Entrypoint
x-callers:
- src/index.ts
x-grounded-paths:
- src/ui/layout.ts
x-hotspot-score: 4.0
---

## What it is

`composeJson` serializes the final speed-test result as JSON for machine-readable CLI output. Open this entrypoint when JSON shape or fields of the final report are wrong.

It lives in `src/ui/layout.ts` next to plain-text and live frame composers.

## How it works

Only `src/index.ts` calls it—the package entry chooses JSON mode after the run completes. It does not drive live rendering.

**Source map**

- `src/ui/` — `layout.ts`

## Public API

- `composeJson` — produce the final JSON result payload.

## How it fits

Caller and blast radius are `src/index.ts`. Changes affect JSON output mode only. No tests are listed in context.

**Used by (product)**

- `src/index.ts`

**Blast radius** — about **1** dependent(s) may need review:

- `src/index.ts`
