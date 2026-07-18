---
description: Entrypoint **timedUpload**. at `src/tester/http-client.ts`. files `http-client.ts`.
  1 caller(s), 3 dependent(s)
resource: src/tester/http-client.ts
title: timedUpload
type: Entrypoint
x-callers:
- measureUpload
x-grounded-paths:
- src/tester/http-client.ts
x-hotspot-score: 3.0
---

## What it is

`timedUpload` performs a single timed upload transfer used by the upload measurement phase. Open this entrypoint when individual upload request timing is wrong.

Resource is `src/tester/http-client.ts`.

## How it works

Only `measureUpload` calls it. Blast radius includes `measureUpload`, `runSpeedTest`, and `src/index.ts`. Sibling of `timedDownload` on the same client module.

**Source map**

- `src/tester/` — `http-client.ts`

## Public API

- `timedUpload` — one timed upload HTTP transfer.

## How it fits

Sole measure caller is `measureUpload`; failures break upload samples before aggregation. No tests are listed in context.

**Used by (product)**

- `measureUpload`

**Blast radius** — about **3** dependent(s) may need review:

- `measureUpload`
- `runSpeedTest`
- `src/index.ts`
