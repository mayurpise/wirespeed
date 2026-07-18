---
description: Entrypoint **bpsToMbps**. at `src/stats/units.ts`. files `units.ts`.
  2 caller(s), 4 dependent(s)
resource: src/stats/units.ts
title: bpsToMbps
type: Entrypoint
x-callers:
- measureDownload
- measureUpload
x-grounded-paths:
- src/stats/units.ts
x-hotspot-score: 1.0
---

## What it is

`bpsToMbps` converts raw bits-per-second rates into megabits-per-second for download and upload reporting. Open this entrypoint when Mbps figures disagree with underlying byte counts.

It is a pure unit helper in `src/stats/units.ts`.

## How it works

Callers are `measureDownload` and `measureUpload`; there is no UI dependency here—only rate conversion before results flow upward. Blast radius includes those measures plus `runSpeedTest` and `src/index.ts`.

**Source map**

- `src/stats/` — `units.ts`

## Public API

- `bpsToMbps` — bits-per-second to megabits-per-second conversion.

## How it fits

Used by both throughput measures; a conversion bug scales every download and upload headline number. No tests are listed in context.

**Used by (product)**

- `measureDownload`
- `measureUpload`

**Blast radius** — about **4** dependent(s) may need review:

- `measureDownload`
- `measureUpload`
- `runSpeedTest`
- `src/index.ts`
