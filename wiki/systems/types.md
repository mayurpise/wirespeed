---
description: Module **types**. at `src/tester/types.ts`. 0 caller(s), 0 dependent(s)
resource: src/tester/types.ts
title: types
type: Module
x-callers: []
x-grounded-paths:
- src/tester/types.ts
x-hotspot-score: 2.0
---

## What it is

`src/tester/types.ts` is the tester package’s shared type definitions module. Open this page when you need the structural types that measurement modules share, rather than a runtime entrypoint.

The graph surface for this module is minimal: it is a types-only leaf with no public runtime exports listed.

## How it works

Resource is `src/tester/types.ts` alone. Context lists no public surface, members, callers, or tests—so this is a leaf type module, not a callable phase. Runtime behavior lives in download, upload, latency, pool, and http-client.

## Public API

No public runtime surface is listed in context. Treat this as a type-declaration leaf for the tester package rather than a function API.

## How it fits

No callers or blast-radius entries are listed—changes here matter only insofar as TypeScript consumers in the tester package import its types. Untested according to context.
