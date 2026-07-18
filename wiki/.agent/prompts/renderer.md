<!-- graphwiki agent writer prompt: renderer — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/renderer.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: renderer
RESOURCE: src/ui/renderer.ts
PUBLIC SURFACE: Renderer, start, stop, update
MEMBERS: Renderer (Class), start (Method), stop (Method), update (Method)
KEY FILES: src/ui/renderer.ts
USED BY (callers): src/index.ts
BLAST RADIUS (dependents): src/index.ts
RELATED: components (systems/components.md), layout (systems/layout.md)
