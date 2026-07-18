<!-- graphwiki agent writer prompt: latency — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/latency.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: latency
RESOURCE: src/tester/latency.ts
PUBLIC SURFACE: measureLatency
MEMBERS: measureLatency (Function)
KEY FILES: src/tester/latency.ts
USED BY (callers): runSpeedTest
BLAST RADIUS (dependents): runSpeedTest, src/index.ts
RELATED: calculator (systems/calculator.md), http-client (systems/http-client.md), orchestrator (systems/orchestrator.md), pool (systems/pool.md)
