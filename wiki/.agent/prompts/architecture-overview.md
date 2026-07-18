<!-- graphwiki agent writer prompt: architecture-overview — DO NOT EDIT.
     Write your prose (the four §SECTION: blocks described in _contract.md)
     to ../responses/architecture-overview.md, then re-run `graphwiki build --backend agent`. -->

# System instructions

You are a technical writer producing the System overview for a human engineering wiki (DeepWiki style). You are given a FIXED inventory of packages, entrypoints, and dependency edges — the ONLY source of truth. Never invent packages, files, or relationships beyond it.

Write 3-5 short paragraphs of plain prose (no markdown headings, no code fences, no frontmatter, no §SECTION markers). Write for a developer opening the wiki for the first time: what the project does, how it is organized, how to enter it (entrypoints), and where risk concentrates. Do not say 'code knowledge graph' or 'derived deterministically'.

# Context — the ONLY source of truth

REQUIRED PACKAGES (17):
  - tester [Module] resource=tester fan_in=0 hotspot=15
  - ui [Module] resource=ui fan_in=0 hotspot=9
  - layout [Module] resource=src/ui/layout.ts fan_in=0 hotspot=4
  - meta [Module] resource=src/meta.ts fan_in=0 hotspot=4
  - stats [Module] resource=stats fan_in=0 hotspot=4
  - calculator [Module] resource=src/stats/calculator.ts fan_in=0 hotspot=3
  - download [Module] resource=src/tester/download.ts fan_in=0 hotspot=3
  - http-client [Module] resource=src/tester/http-client.ts fan_in=0 hotspot=3
  - orchestrator [Module] resource=src/orchestrator.ts fan_in=0 hotspot=3
  - upload [Module] resource=src/tester/upload.ts fan_in=0 hotspot=3
  - components [Module] resource=src/ui/components.ts fan_in=0 hotspot=2
  - latency [Module] resource=src/tester/latency.ts fan_in=0 hotspot=2
  - pool [Module] resource=src/tester/pool.ts fan_in=0 hotspot=2
  - renderer [Module] resource=src/ui/renderer.ts fan_in=0 hotspot=2
  - types [Module] resource=src/tester/types.ts fan_in=0 hotspot=2
  - theme [Module] resource=src/ui/theme.ts fan_in=0 hotspot=1
  - units [Module] resource=src/stats/units.ts fan_in=0 hotspot=1
DEPENDENCY EDGES (20):
  - src/orchestrator.ts --> src/meta.ts
  - src/orchestrator.ts --> src/tester/download.ts
  - src/orchestrator.ts --> src/tester/latency.ts
  - src/orchestrator.ts --> src/tester/upload.ts
  - src/tester/download.ts --> src/stats/calculator.ts
  - src/tester/download.ts --> src/stats/units.ts
  - src/tester/download.ts --> src/tester/http-client.ts
  - src/tester/download.ts --> src/tester/pool.ts
  - src/tester/latency.ts --> src/stats/calculator.ts
  - src/tester/latency.ts --> src/tester/http-client.ts
  - src/tester/latency.ts --> src/tester/pool.ts
  - src/tester/upload.ts --> src/stats/calculator.ts
  - src/tester/upload.ts --> src/stats/units.ts
  - src/tester/upload.ts --> src/tester/http-client.ts
  - src/tester/upload.ts --> src/tester/pool.ts
  - src/ui/layout.ts --> src/stats/units.ts
  - src/ui/layout.ts --> src/ui/components.ts
  - src/ui/layout.ts --> src/ui/theme.ts
  - src/ui/renderer.ts --> src/ui/components.ts
  - src/ui/renderer.ts --> src/ui/layout.ts
ENTRYPOINTS (26):
  - composeFrame @ src/ui/layout.ts
  - composeJson @ src/ui/layout.ts
  - composePlainResult @ src/ui/layout.ts
  - fetchServerMeta @ src/meta.ts
  - computeAggregateBandwidth @ src/stats/calculator.ts
  - computeJitter @ src/stats/calculator.ts
  - computeMedianLatency @ src/stats/calculator.ts
  - ema @ src/stats/calculator.ts
  - measureDownload @ src/tester/download.ts
  - measureUpload @ src/tester/upload.ts
  - percentile @ src/stats/calculator.ts
  - runSpeedTest @ src/orchestrator.ts
  - timedDownload @ src/tester/http-client.ts
  - timedUpload @ src/tester/http-client.ts
  - box @ src/ui/components.ts
  - getSpinnerFrame @ src/ui/components.ts
  - measureLatency @ src/tester/latency.ts
  - progressBar @ src/ui/components.ts
  - resetSpinner @ src/ui/components.ts
  - runPool @ src/tester/pool.ts
  - stripAnsi @ src/ui/components.ts
  - bpsToMbps @ src/stats/units.ts
  - formatBytes @ src/stats/units.ts
  - formatLatency @ src/stats/units.ts
  - formatSpeed @ src/stats/units.ts
  …and 1 more entrypoints
FEATURES (4): composeFrame, measureDownload, measureLatency, measureUpload
