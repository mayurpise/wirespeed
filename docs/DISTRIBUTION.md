# Distribution Strategy for wirespeed

**Goal:** Make `wirespeed` available to users easily and quickly, with minimal friction.

Current state (as of 2026):
- Distributed only via npm (`npx @mayurpise/wirespeed` or `npm install -g`)
- Requires Node.js ≥ 18
- This creates a significant barrier for users who just want a fast, standalone speed test CLI (similar to Ookla's official `speedtest` tool).

---

## Recommended Approach (2026 Best Practice)

**Primary method: Standalone binaries built with Bun (`bun build --compile`)**

### Why Bun + Prebuilt Binaries Wins for wirespeed

- Produces true single-file executables (no Node.js or runtime required on the target machine).
- Excellent startup performance — critical for a speedtest tool.
- Strong `fetch` / HTTP performance (often faster than Node).
- Excellent cross-compilation and asset handling.
- Simple DX compared to Node SEA or legacy `pkg`.
- You can keep the existing npm distribution path unchanged.

This approach matches what many successful modern CLIs are shipping in 2026.

---

## Full Recommended Distribution Channels (Prioritized)

| Rank | Channel                        | Effort | Impact          | Status     | Recommendation |
|------|--------------------------------|--------|-----------------|------------|----------------|
| 1    | GitHub Releases (prebuilt binaries) | Low    | Very High       | Not done   | **Must have** |
| 2    | One-line install script (`curl \| bash`) | Low | High            | Not done   | **Strongly recommended** |
| 3    | Homebrew tap                   | Medium | Highest (macOS) | Not done   | **Do this** |
| 4    | npm / npx (existing)           | None   | Medium-High     | Current    | Keep + improve |
| 5    | Winget / Scoop (Windows)       | Medium | Medium          | Future     | Nice to have |
| 6    | apt / yum / system packages    | High   | High (Linux)    | Future     | Later stage |

### Why This Combination Works

- **GitHub Releases** become the single source of truth for binaries.
- The **curl installer** gives users a one-command experience.
- **Homebrew** delivers the best possible experience on macOS (`brew install`).
- **npm** remains available for Node.js users and for discoverability on the npm registry.

This is the same pattern used by high-quality tools like Bun, Deno, `gh`, `eza`, `bat`, etc.

---

## Concrete Implementation Roadmap

### Phase 1: Core Binary Distribution (Highest ROI)

1. Add Bun compilation support
   ```bash
   bun build src/index.ts --compile --outfile dist/wirespeed
   ```

2. Create a GitHub Actions workflow that:
   - Triggers on version tags (or releases)
   - Builds binaries for all major targets:
     - `linux-x64`, `linux-arm64`
     - `darwin-x64`, `darwin-arm64`
     - `win-x64`, `win-arm64`
   - Attaches the binaries + SHA256 checksums to the GitHub Release

3. Add a simple `install.sh` script at the repo root:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/mayurpise/wirespeed/main/install.sh | bash
   ```

### Phase 2: Polish & Discoverability

- Create a Homebrew tap (either in this repo or a dedicated `homebrew-wirespeed` repo).
- Update the README with a prominent "Quick Install" section (show the curl command first, then Homebrew, then npm).
- Add an auto-updater mechanism inside the CLI (check latest release on GitHub).

### Phase 3: Advanced Channels (Optional)

- Windows: Winget + Scoop manifests
- Linux: Optional apt/yum repositories (via PackageCloud or similar)

---

## Alternative Distribution Options

| Option                        | Pros                                              | Cons                                           | When to Choose |
|-------------------------------|---------------------------------------------------|------------------------------------------------|----------------|
| **Bun `build --compile`** (Recommended) | Best speed + DX in 2026, small binaries, great HTTP | Introduces Bun runtime (still highly compatible) | Default choice |
| **Node.js SEA** (`sea-builder` + esbuild) | Stays 100% in Node.js ecosystem, official         | More complex build, larger binaries, slower startup | Strong desire to avoid new runtimes |
| **`@yao-pkg/pkg`**            | Most mature "just works" experience for Node code | Larger binaries, older approach                | Only if Bun/SEA hit compatibility issues |
| **Deno `deno compile`**       | Excellent security model + reliability            | Slightly larger binaries than Bun              | Security or pure-TS priorities |
| **Rewrite in Go / Rust**      | Tiny static binaries, maximum performance         | Full rewrite of the tool                       | Long-term strategic move (Ookla-level experience) |

**Note:** The official Ookla `speedtest` CLI is written in C++ and distributed through multiple first-class channels. For a TypeScript tool, the **Bun + Releases + Homebrew** path gets you 80-90% of the user experience with far less effort.

---

## Quick Wins (Do These Immediately)

Even before building binaries, improve the current experience:

- Reorganize the README "Install" section — put the easiest method first.
- Add a `--self-update` flag that downloads the latest binary from GitHub Releases.
- Improve npm package metadata (description, keywords, repository links).

---

## Next Steps

1. Decide on the primary path (Bun is recommended).
2. Implement the GitHub Actions binary builder.
3. Add the one-line installer script.
4. Create the Homebrew formula.
5. Update documentation and announce the new installation methods.

---

*Document created from ecosystem research (May 2026). The JavaScript CLI distribution landscape has matured significantly with Bun, official Node SEA, and maintained forks of pkg.*