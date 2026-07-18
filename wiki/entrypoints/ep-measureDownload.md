---
description: Entrypoint **measureDownload**. at `src/tester/download.ts`. files `download.ts`.
  1 caller(s), 2 dependent(s)
resource: src/tester/download.ts
title: measureDownload
type: Entrypoint
x-callers:
- runSpeedTest
x-grounded-paths:
- src/tester/download.ts
x-hotspot-score: 3.0
---

## What it is

`measureDownload` is the phase entrypoint that runs a full download measurement and returns its result to the orchestrator. Open this entrypoint when the download phase of a run fails or returns bad numbers.

Resource is `src/tester/download.ts`.

## How it works

Only `runSpeedTest` calls it. Underneath it uses pool, http-client, and stats (related modules) without exposing those as this entrypoint’s surface.

**Source map**

- `src/tester/` — `download.ts`

## Public API

- `measureDownload` — execute the download measurement phase.

## How it fits

Caller is `runSpeedTest`; blast radius includes `runSpeedTest` and `src/index.ts`. Phase failures break the download leg of the CLI. No tests are listed in context.

**Used by (product)**

- `runSpeedTest`

**Blast radius** — about **2** dependent(s) may need review:

- `runSpeedTest`
- `src/index.ts`
