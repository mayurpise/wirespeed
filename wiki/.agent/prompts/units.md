<!-- graphwiki agent writer prompt: units — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/units.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: units
RESOURCE: src/stats/units.ts
PUBLIC SURFACE: bpsToMbps, formatBytes, formatLatency, formatSpeed
MEMBERS: bpsToMbps (Function), formatBytes (Function), formatLatency (Function), formatSpeed (Function)
KEY FILES: src/stats/units.ts
USED BY (callers): composeFrame, composePlainResult, measureDownload, measureUpload
BLAST RADIUS (dependents): composeFrame, composePlainResult, measureDownload, measureUpload, runSpeedTest, src/index.ts, start, stop
RELATED: download (systems/download.md), layout (systems/layout.md), upload (systems/upload.md)
