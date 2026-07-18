<!-- graphwiki agent writer prompt: ui — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/ui.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

See `_contract.md` in this folder — the shared writer contract, identical for every page. Read it once, then narrate from the context below.

# Context — the ONLY source of truth

CONCEPT TYPE: Module
TITLE: ui
RESOURCE: ui
PUBLIC SURFACE: Renderer, box, colors, composeFrame, composeJson, composePlainResult, getSpinnerFrame, latencyColor, padRight, progressBar, resetSpinner, spinner, spinnerFrame, start, stop, stripAnsi, symbols, unicode, update
MEMBERS: Renderer (Class), box (Function), colors (Variable), composeFrame (Function), composeJson (Function), composePlainResult (Function), getSpinnerFrame (Function), latencyColor (Function), padRight (Function), progressBar (Function), resetSpinner (Function), spinner (Variable), spinnerFrame (Variable), start (Method), stop (Method), stripAnsi (Function), symbols (Variable), unicode (Variable), update (Method)
KEY FILES: src/ui/components.ts, src/ui/layout.ts, src/ui/renderer.ts, src/ui/theme.ts
USED BY (callers): src/index.ts
BLAST RADIUS (dependents): src/index.ts
