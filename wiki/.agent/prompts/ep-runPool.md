<!-- graphwiki agent writer prompt: ep-runPool — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/ep-runPool.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Entrypoint
TITLE: runPool
RESOURCE: src/tester/pool.ts
KEY FILES: src/tester/pool.ts
USED BY (callers): measureDownload, measureLatency, measureUpload
BLAST RADIUS (dependents): measureDownload, measureLatency, measureUpload, runSpeedTest, src/index.ts
