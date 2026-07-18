---
okf_version: "0.1"
---

# Wiki Index

47 page(s) across 47 planned concept(s). Each concept is a markdown file with a frozen `type` frontmatter field; links form the navigable knowledge graph (OKF-compatible).

- **Human detail:** concept pages under `systems/`, `features/`, `entrypoints/`, `reference/` — full graph-grounded bodies.
- **System map:** [architecture.md](architecture.md).
- **LLM / MCP (cheap path):** [.ai-context.md](.ai-context.md) synopsis + `agent/manifest.json` (JSON index, not a wiki page).

## Concept map

### Modules

| Page | Routing key |
| --- | --- |
| [calculator](systems/calculator.md) | Module **calculator**. at `src/stats/calculator.ts`. API: `computeAggregateBandwidth`, `computeJitter`, `computeMedianLatency`, `ema`. files `calculator.ts`. 3 caller(s), 5 dependent(s) |
| [components](systems/components.md) | Module **components**. at `src/ui/components.ts`. API: `box`, `getSpinnerFrame`, `progressBar`, `resetSpinner`. files `components.ts`. 3 caller(s), 4 dependent(s) |
| [download](systems/download.md) | Module **download**. at `src/tester/download.ts`. API: `measureDownload`. files `download.ts`. 1 caller(s), 2 dependent(s) |
| [http-client](systems/http-client.md) | Module **http-client**. at `src/tester/http-client.ts`. API: `parseServerTiming`, `timedDownload`, `timedUpload`. files `http-client.ts`. 3 caller(s), 5 dependent(s) |
| [latency](systems/latency.md) | Module **latency**. at `src/tester/latency.ts`. API: `measureLatency`. files `latency.ts`. 1 caller(s), 2 dependent(s) |
| [layout](systems/layout.md) | Module **layout**. at `src/ui/layout.ts`. API: `composeFrame`, `composeJson`, `composePlainResult`, `padRight`. files `layout.ts`. 3 caller(s), 3 dependent(s) |
| [meta](systems/meta.md) | Module **meta**. at `src/meta.ts`. API: `COLO_CITIES`, `fetchServerMeta`. files `meta.ts`. 1 caller(s), 2 dependent(s) |
| [orchestrator](systems/orchestrator.md) | Module **orchestrator**. at `src/orchestrator.ts`. API: `runSpeedTest`. files `orchestrator.ts`. 1 caller(s), 1 dependent(s) |
| [pool](systems/pool.md) | Module **pool**. at `src/tester/pool.ts`. API: `runPool`, `worker`. files `pool.ts`. 3 caller(s), 5 dependent(s) |
| [renderer](systems/renderer.md) | Module **renderer**. at `src/ui/renderer.ts`. API: `Renderer`, `start`, `stop`, `update`. files `renderer.ts`. 1 caller(s), 1 dependent(s) |
| [stats](systems/stats.md) | Module **stats**. API: `bpsToMbps`, `computeAggregateBandwidth`, `computeJitter`, `computeMedianLatency`. files `calculator.ts`, `units.ts`. 5 caller(s), 9 dependent(s) |
| [tester](systems/tester.md) | Module **tester**. API: `measureDownload`, `measureLatency`, `measureUpload`, `parseServerTiming`. files `download.ts`, `http-client.ts`, `latency.ts`. 1 caller(s), 2 dependent(s) |
| [theme](systems/theme.md) | Module **theme**. at `src/ui/theme.ts`. API: `colors`, `latencyColor`, `symbols`, `unicode`. files `theme.ts`. 1 caller(s), 3 dependent(s) |
| [types](systems/types.md) | Module **types**. at `src/tester/types.ts`. 0 caller(s), 0 dependent(s) |
| [ui](systems/ui.md) | Module **ui**. API: `Renderer`, `box`, `colors`, `composeFrame`. files `components.ts`, `layout.ts`, `renderer.ts`. 1 caller(s), 1 dependent(s) |
| [units](systems/units.md) | Module **units**. at `src/stats/units.ts`. API: `bpsToMbps`, `formatBytes`, `formatLatency`, `formatSpeed`. files `units.ts`. 4 caller(s), 8 dependent(s) |
| [upload](systems/upload.md) | Module **upload**. at `src/tester/upload.ts`. API: `measureUpload`. files `upload.ts`. 1 caller(s), 2 dependent(s) |

### Features

| Page | Routing key |
| --- | --- |
| [feat-composeFrame](features/feat-composeFrame.md) | Feature **composeFrame**. at `src/ui/layout.ts`. files `layout.ts`. 2 caller(s), 2 dependent(s) |
| [feat-measureDownload](features/feat-measureDownload.md) | Feature **measureDownload**. at `src/tester/download.ts`. files `download.ts`. 1 caller(s), 2 dependent(s) |
| [feat-measureLatency](features/feat-measureLatency.md) | Feature **measureLatency**. at `src/tester/latency.ts`. files `latency.ts`. 1 caller(s), 2 dependent(s) |
| [feat-measureUpload](features/feat-measureUpload.md) | Feature **measureUpload**. at `src/tester/upload.ts`. files `upload.ts`. 1 caller(s), 2 dependent(s) |

### Entrypoints

| Page | Routing key |
| --- | --- |
| [ep-box](entrypoints/ep-box.md) | Entrypoint **box**. at `src/ui/components.ts`. files `components.ts`. 1 caller(s), 3 dependent(s) |
| [ep-bpsToMbps](entrypoints/ep-bpsToMbps.md) | Entrypoint **bpsToMbps**. at `src/stats/units.ts`. files `units.ts`. 2 caller(s), 4 dependent(s) |
| [ep-composeFrame](entrypoints/ep-composeFrame.md) | Entrypoint **composeFrame**. at `src/ui/layout.ts`. files `layout.ts`. 2 caller(s), 2 dependent(s) |
| [ep-composeJson](entrypoints/ep-composeJson.md) | Entrypoint **composeJson**. at `src/ui/layout.ts`. files `layout.ts`. 1 caller(s), 1 dependent(s) |
| [ep-composePlainResult](entrypoints/ep-composePlainResult.md) | Entrypoint **composePlainResult**. at `src/ui/layout.ts`. files `layout.ts`. 1 caller(s), 1 dependent(s) |
| [ep-computeAggregateBandwidth](entrypoints/ep-computeAggregateBandwidth.md) | Entrypoint **computeAggregateBandwidth**. at `src/stats/calculator.ts`. files `calculator.ts`. 2 caller(s), 4 dependent(s) |
| [ep-computeJitter](entrypoints/ep-computeJitter.md) | Entrypoint **computeJitter**. at `src/stats/calculator.ts`. files `calculator.ts`. 1 caller(s), 3 dependent(s) |
| [ep-computeMedianLatency](entrypoints/ep-computeMedianLatency.md) | Entrypoint **computeMedianLatency**. at `src/stats/calculator.ts`. files `calculator.ts`. 1 caller(s), 3 dependent(s) |
| [ep-ema](entrypoints/ep-ema.md) | Entrypoint **ema**. at `src/stats/calculator.ts`. files `calculator.ts`. 2 caller(s), 4 dependent(s) |
| [ep-fetchServerMeta](entrypoints/ep-fetchServerMeta.md) | Entrypoint **fetchServerMeta**. at `src/meta.ts`. files `meta.ts`. 1 caller(s), 2 dependent(s) |
| [ep-formatBytes](entrypoints/ep-formatBytes.md) | Entrypoint **formatBytes**. at `src/stats/units.ts`. files `units.ts`. 0 caller(s), 0 dependent(s) |
| [ep-formatLatency](entrypoints/ep-formatLatency.md) | Entrypoint **formatLatency**. at `src/stats/units.ts`. files `units.ts`. 2 caller(s), 5 dependent(s) |
| [ep-formatSpeed](entrypoints/ep-formatSpeed.md) | Entrypoint **formatSpeed**. at `src/stats/units.ts`. files `units.ts`. 2 caller(s), 5 dependent(s) |
| [ep-getSpinnerFrame](entrypoints/ep-getSpinnerFrame.md) | Entrypoint **getSpinnerFrame**. at `src/ui/components.ts`. files `components.ts`. 1 caller(s), 3 dependent(s) |
| [ep-latencyColor](entrypoints/ep-latencyColor.md) | Entrypoint **latencyColor**. at `src/ui/theme.ts`. files `theme.ts`. 1 caller(s), 3 dependent(s) |
| [ep-measureDownload](entrypoints/ep-measureDownload.md) | Entrypoint **measureDownload**. at `src/tester/download.ts`. files `download.ts`. 1 caller(s), 2 dependent(s) |
| [ep-measureLatency](entrypoints/ep-measureLatency.md) | Entrypoint **measureLatency**. at `src/tester/latency.ts`. files `latency.ts`. 1 caller(s), 2 dependent(s) |
| [ep-measureUpload](entrypoints/ep-measureUpload.md) | Entrypoint **measureUpload**. at `src/tester/upload.ts`. files `upload.ts`. 1 caller(s), 2 dependent(s) |
| [ep-percentile](entrypoints/ep-percentile.md) | Entrypoint **percentile**. at `src/stats/calculator.ts`. files `calculator.ts`. 1 caller(s), 3 dependent(s) |
| [ep-progressBar](entrypoints/ep-progressBar.md) | Entrypoint **progressBar**. at `src/ui/components.ts`. files `components.ts`. 1 caller(s), 3 dependent(s) |
| [ep-resetSpinner](entrypoints/ep-resetSpinner.md) | Entrypoint **resetSpinner**. at `src/ui/components.ts`. files `components.ts`. 1 caller(s), 1 dependent(s) |
| [ep-runPool](entrypoints/ep-runPool.md) | Entrypoint **runPool**. at `src/tester/pool.ts`. files `pool.ts`. 3 caller(s), 5 dependent(s) |
| [ep-runSpeedTest](entrypoints/ep-runSpeedTest.md) | Entrypoint **runSpeedTest**. at `src/orchestrator.ts`. files `orchestrator.ts`. 1 caller(s), 1 dependent(s) |
| [ep-stripAnsi](entrypoints/ep-stripAnsi.md) | Entrypoint **stripAnsi**. at `src/ui/components.ts`. files `components.ts`. 2 caller(s), 5 dependent(s) |
| [ep-timedDownload](entrypoints/ep-timedDownload.md) | Entrypoint **timedDownload**. at `src/tester/http-client.ts`. files `http-client.ts`. 2 caller(s), 4 dependent(s) |
| [ep-timedUpload](entrypoints/ep-timedUpload.md) | Entrypoint **timedUpload**. at `src/tester/http-client.ts`. files `http-client.ts`. 1 caller(s), 3 dependent(s) |
