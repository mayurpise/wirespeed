<!-- graphwiki agent writer prompt: ep-computeAggregateBandwidth — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/ep-computeAggregateBandwidth.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Entrypoint
TITLE: computeAggregateBandwidth
RESOURCE: src/stats/calculator.ts
KEY FILES: src/stats/calculator.ts
USED BY (callers): measureDownload, measureUpload
BLAST RADIUS (dependents): measureDownload, measureUpload, runSpeedTest, src/index.ts
