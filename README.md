# Hi, I'm yangdw2024 👋

Graduate researcher in **Organic Photovoltaics (OPV / OSC)** and independent systems engineer building two intersecting open-source stacks:

1. **Computational Chemistry & HPC Tooling** — modernizing quantum chemistry solvers, GPU molecular visualization, wavefunction analysis, and cluster workflows in **Rust / CUDA / Python / TypeScript**.
2. **Local-First AI Agent Infrastructure** — multi-protocol gateways, browser/desktop MCP bridges, and sandboxed research automation tools built for real coding and scientific workflows.

---

## Track 1 · Computational Chemistry & HPC Stack

```text
Structure Prep & Orchestration      Native QC Solver            GPU / Wavefunction Analysis           Cluster Execution
       [ MolForge ]       ───▶       [ CalChem ]       ───▶     [ MolNova ] / [ WaveCraft ]   ───▶  [ HPC Workflows ]
                                 (or Gaussian / GROMACS)                                            [ gaussian-dsh-plugin ]
```

| Project | Role & Clear Boundary | Core Stack | Status |
| :--- | :--- | :--- | :--- |
| [**CalChem**](https://github.com/yangdw2024/CalChem) | Experimental native quantum chemistry CLI solver (SCF, DFT, TD-DFT, gradients, solvation, optional CUDA) | Rust · CUDA | Active (`v0.3.0`, CI green) |
| [**MolForge**](https://github.com/yangdw2024/MolForge) | AI-native computational chemistry workbench (2D/3D structure prep, QC input generation, engine orchestration) | Electron · WebGPU · Rust | Active (`v8.2.0`, CI green) |
| [**MolNova**](https://github.com/yangdw2024/MolNova) | Pure native GPU molecular, MD trajectory, and volumetric desktop visualizer (zero Python/Electron runtime) | Rust · `wgpu` · `egui` · WGSL | Active (`v4.2.0`, CI green) |
| [**WaveCraft**](https://github.com/yangdw2024/WaveCraft) | Wavefunction analysis & Multiwfn interactive workbench (orbitals, ESP, Marching Cubes, spectra) | Rust · React · Three.js | Active (`npm` / `PyPI`) |
| [**gaussian-dsh-plugin**](https://github.com/yangdw2024/gaussian-dsh-plugin) | Three-layer safety-gated Gaussian 16 + Multiwfn MCP server, DSH plugin, and standalone Agent Skills | Python · MCP · JS | Active (`v0.3.0`, CI green) |
| [**GROMACS-GUI**](https://github.com/yangdw2024/GROMACS-GUI) | PyQt5 molecular dynamics workbench with solvent evaporation, PLUMED, and MMPBSA workflows | Python · PyQt5 | Maintained (`v4.4.0-rc.1`) |
| [**hpc-quantchem-workflow**](https://github.com/yangdw2024/hpc-quantchem-workflow) & [**hpc-web-copilot**](https://github.com/yangdw2024/hpc-web-copilot) | Zero-dependency SSH (SGE/Slurm/PBS) quantchem & Marcus workflows + CDP bridge for port-22-blocked university Web HPC portals | Bash · Python · JS | Active (`v1.0.1`) |

---

## Track 2 · Local-First AI Agent Infrastructure

| Project | Focus | Core Stack | Status |
| :--- | :--- | :--- | :--- |
| [**LoomGate**](https://github.com/yangdw2024/LoomGate) | Local-first multi-protocol AI gateway (OpenAI / Anthropic / Gemini IR, prompt-cache sticky routing, stream abort, session replay) | Rust · Tauri 2 · TS | Active (`v2.1.0`, CI green) |
| [**local-browser-mcp**](https://github.com/yangdw2024/local-browser-mcp) | CDP bridge to your real local Chrome/Edge session for authenticated academic portals & Cloudflare-protected docs | TypeScript · CDP · MCP | Active (`v0.4.1`, CI green) |
| [**omni-desktop-mcp**](https://github.com/yangdw2024/omni-desktop-mcp) | Windows UIA tree-diff + dual OCR + background-first desktop automation MCP (macOS/Linux experimental) | Python · Win32 UIA | Active (`v0.3.0`) |
| [**evolve-os**](https://github.com/yangdw2024/evolve-os) | Experimental local multi-island MAP-Elites code evolution engine with micro-dollar ledger & holdout guardrails | Rust · SQLite WAL | Experimental (`v0.1.0`, CI green) |

---

## Ecosystem Utilities & Experimental Tools

These smaller repositories serve specific desktop, localization, benchmarking, or DeepSeek Harness (DSH) ecosystem needs:

- **Desktop & Localization**: [**LexiPatch**](https://github.com/yangdw2024/LexiPatch) (format-preserving software localization & standalone `.exe` patcher) · [**ForgePack**](https://github.com/yangdw2024/ForgePack) (native Rust Win32 `.iss` installer compiler) · [**wbot-lab**](https://github.com/yangdw2024/wbot-lab) (local read-only chat analytics & MCP) · [**AuthLens**](https://github.com/yangdw2024/AuthLens) (local OAuth/login diagnostics extension)
- **DSH Plugins**: [**dsh-silkline**](https://github.com/yangdw2024/dsh-silkline) (mobile E2EE approval PWA) · [**dsh-net-hub**](https://github.com/yangdw2024/dsh-net-hub) (network X-Ray & proxy cockpit) · [**dsh-omni-find**](https://github.com/yangdw2024/dsh-omni-find) (non-destructive `CSS.highlights` search) · [**dsh-plugin-marginalia**](https://github.com/yangdw2024/dsh-plugin-marginalia) (side-channel Q&A panel)
- **Benchmarks & Literature**: [**BenchCraft**](https://github.com/yangdw2024/BenchCraft) (GitHub-native AI benchmark platform; currently seeded with demo dataset) · [**osc-papers-daily**](https://github.com/yangdw2024/osc-papers-daily) (organic solar cell paper tracker)

---

## Current Engineering Priorities

- Consolidating repositories rather than spinning up new prototypes.
- Upgrading from internal unit tests to **independent scientific & protocol reference benchmarks** (`CalChem` vs Gaussian/PySCF, `WaveCraft` vs Multiwfn, `LoomGate` protocol conformance & cache benchmarks).
- Strengthening cross-platform CI, repository hygiene, and sandbox security boundaries.
