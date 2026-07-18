<!-- graphwiki agent writer prompt: theme — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/theme.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: theme
RESOURCE: src/ui/theme.ts
PUBLIC SURFACE: colors, latencyColor, symbols, unicode
MEMBERS: colors (Variable), latencyColor (Function), symbols (Variable), unicode (Variable)
KEY FILES: src/ui/theme.ts
USED BY (callers): composeFrame
BLAST RADIUS (dependents): composeFrame, start, stop
RELATED: layout (systems/layout.md)
