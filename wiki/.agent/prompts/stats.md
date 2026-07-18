<!-- graphwiki agent writer prompt: stats — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/stats.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: stats
RESOURCE: stats
PUBLIC SURFACE: bpsToMbps, computeAggregateBandwidth, computeJitter, computeMedianLatency, ema, formatBytes, formatLatency, formatSpeed, percentile
MEMBERS: bpsToMbps (Function), computeAggregateBandwidth (Function), computeJitter (Function), computeMedianLatency (Function), ema (Function), formatBytes (Function), formatLatency (Function), formatSpeed (Function), percentile (Function)
KEY FILES: src/stats/calculator.ts, src/stats/units.ts
USED BY (callers): composeFrame, composePlainResult, measureDownload, measureLatency, measureUpload
BLAST RADIUS (dependents): composeFrame, composePlainResult, measureDownload, measureLatency, measureUpload, runSpeedTest, src/index.ts, start, stop
