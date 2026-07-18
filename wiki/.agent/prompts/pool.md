<!-- graphwiki agent writer prompt: pool — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/pool.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: pool
RESOURCE: src/tester/pool.ts
PUBLIC SURFACE: runPool, worker
MEMBERS: runPool (Function), worker (Function)
KEY FILES: src/tester/pool.ts
USED BY (callers): measureDownload, measureLatency, measureUpload
BLAST RADIUS (dependents): measureDownload, measureLatency, measureUpload, runSpeedTest, src/index.ts
RELATED: download (systems/download.md), latency (systems/latency.md), upload (systems/upload.md)
