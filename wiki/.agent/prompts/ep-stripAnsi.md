<!-- graphwiki agent writer prompt: ep-stripAnsi — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/ep-stripAnsi.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Entrypoint
TITLE: stripAnsi
RESOURCE: src/ui/components.ts
KEY FILES: src/ui/components.ts
USED BY (callers): box, padRight
BLAST RADIUS (dependents): box, composeFrame, padRight, start, stop
