# Hi, I'm yangdw2024 👋

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--6247--4924-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0006-6247-4924)

Graduate researcher in **Organic Photovoltaics (OPV / OSC)** and independent systems engineer building two intersecting open-source stacks:

1. **Computational Chemistry & HPC Tooling** — modernizing quantum chemistry solvers, GPU molecular visualization, wavefunction analysis, and cluster workflows in **Rust / CUDA / Python / TypeScript**.
2. **Local-First AI Agent Infrastructure** — multi-protocol gateways, least-privilege browser/desktop MCP bridges, and sandboxed research automation tools built for real coding and scientific workflows.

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
| [**MolForge**](https://github.com/yangdw2024/MolForge) | AI-native computational chemistry workbench (2D/3D structure prep, `molforge.provenance.v1`, engine orchestration) | Electron · WebGPU · Rust | Active (`v8.2.0`, Win+Linux CI green) |
| [**MolNova**](https://github.com/yangdw2024/MolNova) | Pure native GPU molecular, MD trajectory, and volumetric desktop visualizer (zero Python/Electron runtime) | Rust · `wgpu` · `egui` · WGSL | Active (`v4.2.0`, CI green) |
| [**WaveCraft**](https://github.com/yangdw2024/WaveCraft) | Multiwfn 3.8 wavefunction workbench (`f64` Cube/Marching Cubes, 300 DPI BWR export, public Multiwfn validation suite) | Rust · React · Three.js | Active (`v4.0.10`, `npm` / `PyPI`, CI green) |
| [**gaussian-dsh-plugin**](https://github.com/yangdw2024/gaussian-dsh-plugin) | Three-layer safety-gated Gaussian 16 + Multiwfn MCP server, Antigravity 2.0 Sidecar, DSH plugin, and Agent Skills | Python · MCP · JS | Active (`v0.5.0`, pure MIT, CI green) |
| [**GROMACS-GUI**](https://github.com/yangdw2024/GROMACS-GUI) | Reproducible PyQt5 MD workbench with OPV solvent-evaporation annealing, pre-run MDP validation, PLUMED & MM/PBSA | Python · PyQt5 | Active (`v4.4.0`, CI green, Non-Commercial 1.0) |
| [**hpc-quantchem-workflow**](https://github.com/yangdw2024/hpc-quantchem-workflow) & [**hpc-web-copilot**](https://github.com/yangdw2024/hpc-web-copilot) | Zero-dependency SSH (SGE/Slurm/PBS) quantchem & Marcus workflows + CDP bridge for port-22-blocked university Web HPC portals | Python · Shell · JS | Active (`v1.0.2` / `v1.1.1`, CI green) |

---

## Track 2 · Local-First AI Agent Infrastructure

| Project | Focus | Core Stack | Status |
| :--- | :--- | :--- | :--- |
| [**LoomGate**](https://github.com/yangdw2024/LoomGate) | Local-first Rust AI gateway for Claude Code, Codex & Gemini CLI (4-protocol fidelity, prefix-cache sticky routing, `Ctrl+C` stop-loss, SQLite replay/diff) | Rust · Tauri 2 · TS | Active (`v2.1.0`, CI green, measured benchmarks) |
| [**local-browser-mcp**](https://github.com/yangdw2024/local-browser-mcp) | Least-privilege CDP bridge to an isolated Research Profile or local Chrome/Edge with domain allowlists, write guards & prompt-injection defense | TypeScript · CDP · MCP | Active (`v0.10.0`, CI green) |
| [**omni-desktop-mcp**](https://github.com/yangdw2024/omni-desktop-mcp) | Windows UIA tree-diff + dual OCR + background-first desktop automation MCP & Antigravity Sidecar (macOS/Linux experimental) | Python · Win32 UIA | Active (`v0.4.1`, CI green) |
| [**evolve-os**](https://github.com/yangdw2024/evolve-os) | Local multi-island MAP-Elites code evolution engine with Docker/container sandbox, micro-dollar ledger & holdout-gated rollback | Rust · SQLite WAL | Active (`v0.2.0`, CI green) |

---

## Benchmarks, Desktop Utilities & Ecosystem Plugins

- **Live AI Benchmarks**: [**BenchCraft**](https://github.com/yangdw2024/BenchCraft) — Zero-cost, GitHub-native AI benchmark platform with 32 containerized (`--network=none`) tasks & real multi-model submissions (**[Live Leaderboard](https://yangdw2024.github.io/BenchCraft/)**)
- **Desktop, Ops & Localization**: [**LexiPatch**](https://github.com/yangdw2024/LexiPatch) (`v2.0.1`, format-preserving localization & standalone `.exe` patcher) · [**ForgePack**](https://github.com/yangdw2024/ForgePack) (`v3.1.0`, native Rust Win32 `.iss` installer compiler with 10 GB+ spanning) · [**VPSForge**](https://github.com/yangdw2024/VPSForge) (`v0.1.1`, idempotent Ansible + Python CLI VPS provisioning framework with anti-lockout rollback) · [**wbot-lab**](https://github.com/yangdw2024/wbot-lab) (`v1.1.0`, local read-only chat analytics & MCP) · [**AuthLens**](https://github.com/yangdw2024/AuthLens) (`v2.0.0`, local OAuth/login diagnostics extension)
- **DSH Plugins**: [**dsh-silkline**](https://github.com/yangdw2024/dsh-silkline) (`v0.3.1`, mobile E2EE v2 approval PWA) · [**dsh-net-hub**](https://github.com/yangdw2024/dsh-net-hub) (`v3.0.1`, network X-Ray & Mihomo cockpit) · [**dsh-omni-find**](https://github.com/yangdw2024/dsh-omni-find) (`v1.1.3`, non-destructive `CSS.highlights` search) · [**dsh-plugin-marginalia**](https://github.com/yangdw2024/dsh-plugin-marginalia) (`v0.4.7`, side-channel Q&A panel)
- **Literature**: [**osc-papers-daily**](https://github.com/yangdw2024/osc-papers-daily) (organic solar cell paper tracker)

---

## Current Engineering Priorities

- **Focus & Freeze**: Consolidating existing flagships and freezing new public prototypes to prioritize real-world validation and user feedback.
- **Scientific & Protocol Benchmarks**: Advancing `CalChem` numerical accuracy vs. Gaussian 16 / PySCF (TD-DFT, gradients, multi-arch CUDA), expanding `WaveCraft` Multiwfn validation, and publishing reproducible live-upstream `LoomGate` benchmarks.
- **Real-World Research Integration**: Dogfooding the full computational chemistry stack on active organic photovoltaics (OPV) research workflows.
