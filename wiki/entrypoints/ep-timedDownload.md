---
description: Entrypoint **timedDownload**. at `src/tester/http-client.ts`. files `http-client.ts`.
  2 caller(s), 4 dependent(s)
resource: src/tester/http-client.ts
title: timedDownload
type: Entrypoint
x-callers:
- measureDownload
- measureLatency
x-grounded-paths:
- src/tester/http-client.ts
x-hotspot-score: 3.0
---

## What it is

`timedDownload` performs a single timed download transfer used by measurement phases. Open this entrypoint when individual download request timing is wrong.

Resource is `src/tester/http-client.ts`.

## How it works

Callers are `measureDownload` and `measureLatency` (latency may use download-style probes). Blast radius includes those measures plus `runSpeedTest` and `src/index.ts`.

**Source map**

- `src/tester/` — `http-client.ts`

## Public API

- `timedDownload` — one timed download HTTP transfer.

## How it fits

Shared by download and latency phases; client bugs corrupt samples before aggregation. No tests are listed in context.

**Used by (product)**

- `measureDownload`
- `measureLatency`

**Blast radius** — about **4** dependent(s) may need review:

- `measureDownload`
- `measureLatency`
- `runSpeedTest`
- `src/index.ts`
