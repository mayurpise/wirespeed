§SECTION: purpose
`src/ui/theme.ts` holds terminal appearance tokens: color maps, latency color selection, and symbol/unicode glyphs used in frames. Open this page when colors or glyphs look wrong but layout structure is fine.

It is a leaf styling module for composeFrame.

§SECTION: architecture
Exports `colors`, `latencyColor`, `symbols`, and `unicode`. The only listed caller is `composeFrame`; blast radius includes `composeFrame` plus renderer `start`/`stop`. Related module is layout. No measurement logic lives here.

§SECTION: key_types
- `colors` — palette tokens for terminal styling.
- `latencyColor` — map latency values to display colors.
- `symbols` / `unicode` — glyph sets used in frames and widgets.

§SECTION: fit
Only `composeFrame` calls it directly; dependents also include `start` and `stop` via the live path. Theme edits recolor every live and finalized frame. No tests are listed in context.

§SECTION: search_question
where are terminal colors symbols and latency colors defined
