<!-- graphwiki agent writer prompt: ep-computeMedianLatency — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/ep-computeMedianLatency.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Entrypoint
TITLE: computeMedianLatency
RESOURCE: src/stats/calculator.ts
KEY FILES: src/stats/calculator.ts
USED BY (callers): measureLatency
BLAST RADIUS (dependents): measureLatency, runSpeedTest, src/index.ts
