<!-- graphwiki agent writer prompt: http-client — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/http-client.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: http-client
RESOURCE: src/tester/http-client.ts
PUBLIC SURFACE: parseServerTiming, timedDownload, timedUpload
MEMBERS: parseServerTiming (Function), timedDownload (Function), timedUpload (Function)
KEY FILES: src/tester/http-client.ts
USED BY (callers): measureDownload, measureLatency, measureUpload
BLAST RADIUS (dependents): measureDownload, measureLatency, measureUpload, runSpeedTest, src/index.ts
RELATED: download (systems/download.md), latency (systems/latency.md), upload (systems/upload.md)
