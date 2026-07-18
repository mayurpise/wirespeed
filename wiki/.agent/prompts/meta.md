<!-- graphwiki agent writer prompt: meta — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/meta.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: meta
RESOURCE: src/meta.ts
PUBLIC SURFACE: COLO_CITIES, fetchServerMeta
MEMBERS: COLO_CITIES (Variable), fetchServerMeta (Function)
KEY FILES: src/meta.ts
USED BY (callers): runSpeedTest
BLAST RADIUS (dependents): runSpeedTest, src/index.ts
RELATED: orchestrator (systems/orchestrator.md)
