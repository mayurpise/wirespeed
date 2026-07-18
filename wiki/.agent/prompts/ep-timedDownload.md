<!-- graphwiki agent writer prompt: ep-timedDownload — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/ep-timedDownload.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Entrypoint
TITLE: timedDownload
RESOURCE: src/tester/http-client.ts
KEY FILES: src/tester/http-client.ts
USED BY (callers): measureDownload, measureLatency
BLAST RADIUS (dependents): measureDownload, measureLatency, runSpeedTest, src/index.ts
