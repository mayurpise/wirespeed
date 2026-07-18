<!-- graphwiki agent writer prompt: tester — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/tester.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: tester
RESOURCE: tester
PUBLIC SURFACE: measureDownload, measureLatency, measureUpload, parseServerTiming, runPool, timedDownload, timedUpload, worker
MEMBERS: measureDownload (Function), measureLatency (Function), measureUpload (Function), parseServerTiming (Function), runPool (Function), timedDownload (Function), timedUpload (Function), worker (Function)
KEY FILES: src/tester/download.ts, src/tester/http-client.ts, src/tester/latency.ts, src/tester/pool.ts, src/tester/upload.ts
USED BY (callers): runSpeedTest
BLAST RADIUS (dependents): runSpeedTest, src/index.ts
