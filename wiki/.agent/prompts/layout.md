<!-- graphwiki agent writer prompt: layout — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/layout.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: layout
RESOURCE: src/ui/layout.ts
PUBLIC SURFACE: composeFrame, composeJson, composePlainResult, padRight
MEMBERS: composeFrame (Function), composeJson (Function), composePlainResult (Function), padRight (Function)
KEY FILES: src/ui/layout.ts
USED BY (callers): src/index.ts, start, stop
BLAST RADIUS (dependents): src/index.ts, start, stop
RELATED: components (systems/components.md), renderer (systems/renderer.md), theme (systems/theme.md), units (systems/units.md)
