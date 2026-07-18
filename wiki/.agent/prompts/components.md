<!-- graphwiki agent writer prompt: components — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/components.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: components
RESOURCE: src/ui/components.ts
PUBLIC SURFACE: box, getSpinnerFrame, progressBar, resetSpinner, spinner, spinnerFrame, stripAnsi
MEMBERS: box (Function), getSpinnerFrame (Function), progressBar (Function), resetSpinner (Function), spinner (Variable), spinnerFrame (Variable), stripAnsi (Function)
KEY FILES: src/ui/components.ts
USED BY (callers): composeFrame, padRight, start
BLAST RADIUS (dependents): composeFrame, padRight, start, stop
RELATED: layout (systems/layout.md), renderer (systems/renderer.md)
