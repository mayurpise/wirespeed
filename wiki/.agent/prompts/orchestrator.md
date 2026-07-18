<!-- graphwiki agent writer prompt: orchestrator — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/orchestrator.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: orchestrator
RESOURCE: src/orchestrator.ts
PUBLIC SURFACE: runSpeedTest
MEMBERS: runSpeedTest (Function)
KEY FILES: src/orchestrator.ts
USED BY (callers): src/index.ts
BLAST RADIUS (dependents): src/index.ts
RELATED: download (systems/download.md), latency (systems/latency.md), meta (systems/meta.md), upload (systems/upload.md)
