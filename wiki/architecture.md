# Architecture

## System overview

Wirespeed is a CLI speed-test tool: it measures download, upload, and latency against a remote server, then prints live terminal UI and final results. The codebase is a thin TypeScript package organized into three main packages—tester (measurement), stats (math and formatting), and ui (terminal presentation)—plus a single orchestrator that sequences a full run and a meta helper for server/colo metadata.

Risk and complexity concentrate in the tester package (hotspot 15): download, upload, latency, pool concurrency, and the low-level http-client that times transfers. The ui package (hotspot 9) owns live rendering—layout composition, components (spinner, progress bar, box), theme tokens, and the Renderer lifecycle. Stats sits under both paths: calculator and units turn raw bytes and samples into Mbps, jitter, median latency, and human-readable strings used by measures and layout.

Entry is through runSpeedTest in the orchestrator, which depends on meta, the three measure modules, and the renderer. Feature-level surfaces mirror that: runSpeedTest, measureDownload, measureUpload, measureLatency, and composeFrame. Downstream helpers—runPool, timedDownload/timedUpload, percentile/ema/jitter, formatters, and UI primitives—are the building blocks those features call.

Dependency flow is one-way from orchestrator into tester and ui, and from tester/ui into stats. Changing calculator or units ripples into download, upload, latency, and layout; changing the http-client or pool affects all three measures. For onboarding, start at runSpeedTest, then open the measure you care about and the layout/renderer path that displays it.

## System diagram

Cross-package dependencies, synthesized deterministically from the
code graph (🔥 = churn hotspot). Not LLM-drawn.

```mermaid
flowchart LR
    n_src_2f_orchestrator_2e_ts["runSpeedTest (Entrypoint) 🔥"] --> n_src_2f_meta_2e_ts["fetchServerMeta (Entrypoint) 🔥"]
    n_src_2f_orchestrator_2e_ts["runSpeedTest (Entrypoint) 🔥"] --> n_src_2f_tester_2f_download_2e_ts["measureDownload (Feature) 🔥"]
    n_src_2f_orchestrator_2e_ts["runSpeedTest (Entrypoint) 🔥"] --> n_src_2f_tester_2f_latency_2e_ts["measureLatency (Feature) 🔥"]
    n_src_2f_orchestrator_2e_ts["runSpeedTest (Entrypoint) 🔥"] --> n_src_2f_tester_2f_upload_2e_ts["measureUpload (Feature) 🔥"]
    n_src_2f_tester_2f_download_2e_ts["measureDownload (Feature) 🔥"] --> n_src_2f_stats_2f_calculator_2e_ts["percentile (Entrypoint) 🔥"]
    n_src_2f_tester_2f_download_2e_ts["measureDownload (Feature) 🔥"] --> n_src_2f_stats_2f_units_2e_ts["formatSpeed (Entrypoint) 🔥"]
    n_src_2f_tester_2f_download_2e_ts["measureDownload (Feature) 🔥"] --> n_src_2f_tester_2f_http_2d_client_2e_ts["timedUpload (Entrypoint) 🔥"]
    n_src_2f_tester_2f_download_2e_ts["measureDownload (Feature) 🔥"] --> n_src_2f_tester_2f_pool_2e_ts["runPool (Entrypoint) 🔥"]
    n_src_2f_tester_2f_latency_2e_ts["measureLatency (Feature) 🔥"] --> n_src_2f_stats_2f_calculator_2e_ts["percentile (Entrypoint) 🔥"]
    n_src_2f_tester_2f_latency_2e_ts["measureLatency (Feature) 🔥"] --> n_src_2f_tester_2f_http_2d_client_2e_ts["timedUpload (Entrypoint) 🔥"]
    n_src_2f_tester_2f_latency_2e_ts["measureLatency (Feature) 🔥"] --> n_src_2f_tester_2f_pool_2e_ts["runPool (Entrypoint) 🔥"]
    n_src_2f_tester_2f_upload_2e_ts["measureUpload (Feature) 🔥"] --> n_src_2f_stats_2f_calculator_2e_ts["percentile (Entrypoint) 🔥"]
    n_src_2f_tester_2f_upload_2e_ts["measureUpload (Feature) 🔥"] --> n_src_2f_stats_2f_units_2e_ts["formatSpeed (Entrypoint) 🔥"]
    n_src_2f_tester_2f_upload_2e_ts["measureUpload (Feature) 🔥"] --> n_src_2f_tester_2f_http_2d_client_2e_ts["timedUpload (Entrypoint) 🔥"]
    n_src_2f_tester_2f_upload_2e_ts["measureUpload (Feature) 🔥"] --> n_src_2f_tester_2f_pool_2e_ts["runPool (Entrypoint) 🔥"]
    n_src_2f_ui_2f_layout_2e_ts["composeFrame (Feature) 🔥"] --> n_src_2f_stats_2f_units_2e_ts["formatSpeed (Entrypoint) 🔥"]
    n_src_2f_ui_2f_layout_2e_ts["composeFrame (Feature) 🔥"] --> n_src_2f_ui_2f_components_2e_ts["stripAnsi (Entrypoint) 🔥"]
    n_src_2f_ui_2f_layout_2e_ts["composeFrame (Feature) 🔥"] --> n_src_2f_ui_2f_theme_2e_ts["latencyColor (Entrypoint) 🔥"]
    n_src_2f_ui_2f_renderer_2e_ts["renderer (Module) 🔥"] --> n_src_2f_ui_2f_components_2e_ts["stripAnsi (Entrypoint) 🔥"]
    n_src_2f_ui_2f_renderer_2e_ts["renderer (Module) 🔥"] --> n_src_2f_ui_2f_layout_2e_ts["composeFrame (Feature) 🔥"]
```

## Package hierarchy

Folder containment among required packages (useful when CALLS edges
across packages are sparse).

```mermaid
flowchart TB
    n_repo["repo"]
    n_repo --> n_src_2f_meta_2e_ts["fetchServerMeta (Entrypoint) 🔥"]
    n_repo --> n_src_2f_orchestrator_2e_ts["runSpeedTest (Entrypoint) 🔥"]
    n_repo --> n_src_2f_stats_2f_calculator_2e_ts["percentile (Entrypoint) 🔥"]
    n_repo --> n_src_2f_stats_2f_units_2e_ts["formatSpeed (Entrypoint) 🔥"]
    n_repo --> n_src_2f_tester_2f_download_2e_ts["measureDownload (Feature) 🔥"]
    n_repo --> n_src_2f_tester_2f_http_2d_client_2e_ts["timedUpload (Entrypoint) 🔥"]
    n_repo --> n_src_2f_tester_2f_latency_2e_ts["measureLatency (Feature) 🔥"]
    n_repo --> n_src_2f_tester_2f_pool_2e_ts["runPool (Entrypoint) 🔥"]
    n_repo --> n_src_2f_tester_2f_types_2e_ts["types (Module) 🔥"]
    n_repo --> n_src_2f_tester_2f_upload_2e_ts["measureUpload (Feature) 🔥"]
    n_repo --> n_src_2f_ui_2f_components_2e_ts["stripAnsi (Entrypoint) 🔥"]
    n_repo --> n_src_2f_ui_2f_layout_2e_ts["composeFrame (Feature) 🔥"]
    n_repo --> n_src_2f_ui_2f_renderer_2e_ts["renderer (Module) 🔥"]
    n_repo --> n_src_2f_ui_2f_theme_2e_ts["latencyColor (Entrypoint) 🔥"]
    n_repo --> n_stats["stats (Module) 🔥"]
    n_repo --> n_tester["tester (Module) 🔥"]
    n_repo --> n_ui["ui (Module) 🔥"]
```

## Coverage

```json
{
  "deferred": 0,
  "expected": 47,
  "required": 47,
  "type_Entrypoint": 26,
  "type_Feature": 4,
  "type_Module": 17
}
```

47 required page(s), 0 deferred (seen by coverage law, not written).

## Packages & subsystems

| Concept | Type | Resource | fan_in | hotspot |
| --- | --- | --- | --- | --- |
| [tester](systems/tester.md) | Module | `tester` | 0 | 15 |
| [ui](systems/ui.md) | Module | `ui` | 0 | 9 |
| [layout](systems/layout.md) | Module | `src/ui/layout.ts` | 0 | 4 |
| [meta](systems/meta.md) | Module | `src/meta.ts` | 0 | 4 |
| [stats](systems/stats.md) | Module | `stats` | 0 | 4 |
| [calculator](systems/calculator.md) | Module | `src/stats/calculator.ts` | 0 | 3 |
| [download](systems/download.md) | Module | `src/tester/download.ts` | 0 | 3 |
| [http-client](systems/http-client.md) | Module | `src/tester/http-client.ts` | 0 | 3 |
| [orchestrator](systems/orchestrator.md) | Module | `src/orchestrator.ts` | 0 | 3 |
| [upload](systems/upload.md) | Module | `src/tester/upload.ts` | 0 | 3 |
| [components](systems/components.md) | Module | `src/ui/components.ts` | 0 | 2 |
| [latency](systems/latency.md) | Module | `src/tester/latency.ts` | 0 | 2 |
| [pool](systems/pool.md) | Module | `src/tester/pool.ts` | 0 | 2 |
| [renderer](systems/renderer.md) | Module | `src/ui/renderer.ts` | 0 | 2 |
| [types](systems/types.md) | Module | `src/tester/types.ts` | 0 | 2 |
| [theme](systems/theme.md) | Module | `src/ui/theme.ts` | 0 | 1 |
| [units](systems/units.md) | Module | `src/stats/units.ts` | 0 | 1 |

## Cross-package features

| Concept | Type | Resource | fan_in | hotspot |
| --- | --- | --- | --- | --- |
| [composeFrame](features/feat-composeFrame.md) | Feature | `src/ui/layout.ts` | 2 | 4 |
| [measureDownload](features/feat-measureDownload.md) | Feature | `src/tester/download.ts` | 2 | 3 |
| [measureUpload](features/feat-measureUpload.md) | Feature | `src/tester/upload.ts` | 2 | 3 |
| [measureLatency](features/feat-measureLatency.md) | Feature | `src/tester/latency.ts` | 2 | 2 |

## Entrypoints

| Concept | Type | Resource | fan_in | hotspot |
| --- | --- | --- | --- | --- |
| [composeFrame](entrypoints/ep-composeFrame.md) | Entrypoint | `src/ui/layout.ts` | 0 | 4 |
| [composeJson](entrypoints/ep-composeJson.md) | Entrypoint | `src/ui/layout.ts` | 0 | 4 |
| [composePlainResult](entrypoints/ep-composePlainResult.md) | Entrypoint | `src/ui/layout.ts` | 0 | 4 |
| [fetchServerMeta](entrypoints/ep-fetchServerMeta.md) | Entrypoint | `src/meta.ts` | 0 | 4 |
| [computeAggregateBandwidth](entrypoints/ep-computeAggregateBandwidth.md) | Entrypoint | `src/stats/calculator.ts` | 0 | 3 |
| [computeJitter](entrypoints/ep-computeJitter.md) | Entrypoint | `src/stats/calculator.ts` | 0 | 3 |
| [computeMedianLatency](entrypoints/ep-computeMedianLatency.md) | Entrypoint | `src/stats/calculator.ts` | 0 | 3 |
| [ema](entrypoints/ep-ema.md) | Entrypoint | `src/stats/calculator.ts` | 0 | 3 |
| [measureDownload](entrypoints/ep-measureDownload.md) | Entrypoint | `src/tester/download.ts` | 0 | 3 |
| [measureUpload](entrypoints/ep-measureUpload.md) | Entrypoint | `src/tester/upload.ts` | 0 | 3 |
| [percentile](entrypoints/ep-percentile.md) | Entrypoint | `src/stats/calculator.ts` | 0 | 3 |
| [runSpeedTest](entrypoints/ep-runSpeedTest.md) | Entrypoint | `src/orchestrator.ts` | 0 | 3 |
| [timedDownload](entrypoints/ep-timedDownload.md) | Entrypoint | `src/tester/http-client.ts` | 0 | 3 |
| [timedUpload](entrypoints/ep-timedUpload.md) | Entrypoint | `src/tester/http-client.ts` | 0 | 3 |
| [box](entrypoints/ep-box.md) | Entrypoint | `src/ui/components.ts` | 0 | 2 |
| [getSpinnerFrame](entrypoints/ep-getSpinnerFrame.md) | Entrypoint | `src/ui/components.ts` | 0 | 2 |
| [measureLatency](entrypoints/ep-measureLatency.md) | Entrypoint | `src/tester/latency.ts` | 0 | 2 |
| [progressBar](entrypoints/ep-progressBar.md) | Entrypoint | `src/ui/components.ts` | 0 | 2 |
| [resetSpinner](entrypoints/ep-resetSpinner.md) | Entrypoint | `src/ui/components.ts` | 0 | 2 |
| [runPool](entrypoints/ep-runPool.md) | Entrypoint | `src/tester/pool.ts` | 0 | 2 |
| [stripAnsi](entrypoints/ep-stripAnsi.md) | Entrypoint | `src/ui/components.ts` | 0 | 2 |
| [bpsToMbps](entrypoints/ep-bpsToMbps.md) | Entrypoint | `src/stats/units.ts` | 0 | 1 |
| [formatBytes](entrypoints/ep-formatBytes.md) | Entrypoint | `src/stats/units.ts` | 0 | 1 |
| [formatLatency](entrypoints/ep-formatLatency.md) | Entrypoint | `src/stats/units.ts` | 0 | 1 |
| [formatSpeed](entrypoints/ep-formatSpeed.md) | Entrypoint | `src/stats/units.ts` | 0 | 1 |
| [latencyColor](entrypoints/ep-latencyColor.md) | Entrypoint | `src/ui/theme.ts` | 0 | 1 |

