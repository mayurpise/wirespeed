<!-- graphwiki agent writer prompt: calculator — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/calculator.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: calculator
RESOURCE: src/stats/calculator.ts
PUBLIC SURFACE: computeAggregateBandwidth, computeJitter, computeMedianLatency, ema, percentile
MEMBERS: computeAggregateBandwidth (Function), computeJitter (Function), computeMedianLatency (Function), ema (Function), percentile (Function)
KEY FILES: src/stats/calculator.ts
USED BY (callers): measureDownload, measureLatency, measureUpload
BLAST RADIUS (dependents): measureDownload, measureLatency, measureUpload, runSpeedTest, src/index.ts
RELATED: download (systems/download.md), latency (systems/latency.md), upload (systems/upload.md)
