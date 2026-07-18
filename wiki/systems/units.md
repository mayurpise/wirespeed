---
description: 'Module **units**. at `src/stats/units.ts`. API: `bpsToMbps`, `formatBytes`,
  `formatLatency`, `formatSpeed`. files `units.ts`. 4 caller(s), 8 dependent(s)'
resource: src/stats/units.ts
title: units
type: Module
x-callers:
- composeFrame
- composePlainResult
- measureDownload
- measureUpload
x-grounded-paths:
- src/stats/units.ts
x-hotspot-score: 1.0
---

## What it is

`src/stats/units.ts` converts and formats quantities for display and measure helpers: bits-per-second to Mbps, plus human-readable bytes, speeds, and latencies. Open this page when labels or unit conversion look wrong while raw samples are fine.

It is shared by measurement phases and layout composition.

## How it works

Exports `bpsToMbps`, `formatBytes`, `formatSpeed`, and `formatLatency`. Callers include `measureDownload`, `measureUpload`, `composeFrame`, and `composePlainResult`. Related modules are download, upload, and layout. Calculator stays separate—this file is conversion and presentation strings.

**Source map**

- `src/stats/` — `units.ts`

## Public API

- `bpsToMbps` — convert bits-per-second into megabits-per-second.
- `formatBytes` / `formatSpeed` / `formatLatency` — string formatters for UI and plain results.


- `bpsToMbps`
- `formatBytes`
- `formatLatency`
- `formatSpeed`

## How it fits

Direct callers are measures and frame/plain composition; blast radius also includes `runSpeedTest`, `src/index.ts`, and renderer `start`/`stop`. Formatter changes alter every on-screen number without touching HTTP. No tests are listed in context.

**Used by (product)**

- `composeFrame`
- `composePlainResult`
- `measureDownload`
- `measureUpload`

**Blast radius** — about **8** dependent(s) may need review:

- `composeFrame`
- `composePlainResult`
- `measureDownload`
- `measureUpload`
- `runSpeedTest`
- `src/index.ts`
- `start`
- `stop`

## See also

- [download](../systems/download.md)
- [layout](../systems/layout.md)
- [upload](../systems/upload.md)
