<!-- graphwiki agent writer prompt: feat-measureLatency — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/feat-measureLatency.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Feature
TITLE: measureLatency
RESOURCE: src/tester/latency.ts
KEY FILES: src/tester/latency.ts
USED BY (callers): runSpeedTest
BLAST RADIUS (dependents): runSpeedTest, src/index.ts
