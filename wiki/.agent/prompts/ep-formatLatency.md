<!-- graphwiki agent writer prompt: ep-formatLatency — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/ep-formatLatency.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Entrypoint
TITLE: formatLatency
RESOURCE: src/stats/units.ts
KEY FILES: src/stats/units.ts
USED BY (callers): composeFrame, composePlainResult
BLAST RADIUS (dependents): composeFrame, composePlainResult, src/index.ts, start, stop
