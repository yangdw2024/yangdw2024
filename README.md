# Hi, I'm yangdw2024 👋

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--6247--4924-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0006-6247-4924)
[![Zenodo Archive](https://img.shields.io/badge/Zenodo-23_Software_DOIs-1682D4?logo=zenodo&logoColor=white)](https://zenodo.org/search?q=creators.orcid%3A%220009-0006-6247-4924%22)
[![Interactive Ecosystem Hub](https://img.shields.io/badge/Project_Websites-28_Live_Sites-2563EB?logo=githubpages&logoColor=white)](https://yangdw2024.github.io/agy-marketplace/)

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

| Project | Role & Clear Boundary | Core Stack | Latest Release & CI |
| :--- | :--- | :--- | :--- |
| [**CalChem**](https://github.com/yangdw2024/CalChem) | Experimental native quantum chemistry CLI solver (SCF, DFT, TD-DFT, gradients, solvation, optional CUDA) | Rust · CUDA | [![Release](https://img.shields.io/github/v/release/yangdw2024/CalChem?style=flat-square&label=)](https://github.com/yangdw2024/CalChem/releases) · [CI](https://github.com/yangdw2024/CalChem/actions) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24931948.svg)](https://doi.org/10.5281/zenodo.24931948) |
| [**MolForge**](https://github.com/yangdw2024/MolForge) | AI-native computational chemistry workbench (2D/3D structure prep, `molforge.provenance.v1`, engine orchestration) | Electron · WebGPU · Rust | [![Release](https://img.shields.io/github/v/release/yangdw2024/MolForge?style=flat-square&label=)](https://github.com/yangdw2024/MolForge/releases) · [CI](https://github.com/yangdw2024/MolForge/actions) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24931903.svg)](https://doi.org/10.5281/zenodo.24931903) |
| [**MolNova**](https://github.com/yangdw2024/MolNova) | Pure native GPU molecular, MD trajectory, and volumetric desktop visualizer (zero Python/Electron runtime) | Rust · `wgpu` · `egui` · WGSL | [![Release](https://img.shields.io/github/v/release/yangdw2024/MolNova?style=flat-square&label=)](https://github.com/yangdw2024/MolNova/releases) · [CI](https://github.com/yangdw2024/MolNova/actions) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24932741.svg)](https://doi.org/10.5281/zenodo.24932741) |
| [**WaveCraft**](https://github.com/yangdw2024/WaveCraft) | Multiwfn 3.8 wavefunction workbench (`f64` Cube/Marching Cubes, 300 DPI BWR export, public Multiwfn validation suite) | Rust · React · Three.js | [![Release](https://img.shields.io/github/v/release/yangdw2024/WaveCraft?style=flat-square&label=)](https://github.com/yangdw2024/WaveCraft/releases) · `npm` / `PyPI` · [CI](https://github.com/yangdw2024/WaveCraft/actions) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24931956.svg)](https://doi.org/10.5281/zenodo.24931956) |
| [**gaussian-dsh-plugin**](https://github.com/yangdw2024/gaussian-dsh-plugin) | Three-layer safety-gated Gaussian 16 + Multiwfn MCP server, Antigravity 2.0 Sidecar, DSH plugin, and Agent Skills | Python · MCP · JS | [![Release](https://img.shields.io/github/v/release/yangdw2024/gaussian-dsh-plugin?style=flat-square&label=)](https://github.com/yangdw2024/gaussian-dsh-plugin/releases) · MIT · [CI](https://github.com/yangdw2024/gaussian-dsh-plugin/actions) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24931962.svg)](https://doi.org/10.5281/zenodo.24931962) |
| [**GROMACS-GUI**](https://github.com/yangdw2024/GROMACS-GUI) | Reproducible PyQt5 MD workbench with OPV solvent-evaporation annealing, pre-run MDP validation, PLUMED & MM/PBSA | Python · PyQt5 | [![Release](https://img.shields.io/github/v/release/yangdw2024/GROMACS-GUI?style=flat-square&label=)](https://github.com/yangdw2024/GROMACS-GUI/releases) · MIT · [CI](https://github.com/yangdw2024/GROMACS-GUI/actions) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24931958.svg)](https://doi.org/10.5281/zenodo.24931958) |
| [**DynaMol**](https://github.com/yangdw2024/DynaMol) | Clean-room Rust + CUDA classical molecular dynamics engine for OPV thin-film equilibration and evaporation | Rust · CUDA | [![Release](https://img.shields.io/github/v/release/yangdw2024/DynaMol?style=flat-square&label=)](https://github.com/yangdw2024/DynaMol/releases) · MIT · [CI](https://github.com/yangdw2024/DynaMol/actions) |
| [**hpc-quantchem-workflow**](https://github.com/yangdw2024/hpc-quantchem-workflow) & [**hpc-web-copilot**](https://github.com/yangdw2024/hpc-web-copilot) | Zero-dependency SSH (SGE/Slurm/PBS) quantchem & Marcus workflows + CDP bridge for port-22-blocked university Web HPC portals | Python · Shell · JS | [![Release](https://img.shields.io/github/v/release/yangdw2024/hpc-quantchem-workflow?style=flat-square&label=)](https://github.com/yangdw2024/hpc-quantchem-workflow/releases) [![Release](https://img.shields.io/github/v/release/yangdw2024/hpc-web-copilot?style=flat-square&label=)](https://github.com/yangdw2024/hpc-web-copilot/releases) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24932719.svg)](https://doi.org/10.5281/zenodo.24932719) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24932721.svg)](https://doi.org/10.5281/zenodo.24932721) |

---

## Track 2 · Local-First AI Agent Infrastructure

| Project | Focus | Core Stack | Latest Release & CI |
| :--- | :--- | :--- | :--- |
| [**LoomGate**](https://github.com/yangdw2024/LoomGate) | Local-first Rust AI gateway for Claude Code, Codex & Gemini CLI (4-protocol fidelity, prefix-cache sticky routing, `Ctrl+C` stop-loss, SQLite replay/diff) | Rust · Tauri 2 · TS | [![Release](https://img.shields.io/github/v/release/yangdw2024/LoomGate?style=flat-square&label=)](https://github.com/yangdw2024/LoomGate/releases) · [CI](https://github.com/yangdw2024/LoomGate/actions) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24932736.svg)](https://doi.org/10.5281/zenodo.24932736) |
| [**local-browser-mcp**](https://github.com/yangdw2024/local-browser-mcp) | Least-privilege CDP bridge to an isolated Research Profile or local Chrome/Edge with domain allowlists, write guards & prompt-injection defense | TypeScript · CDP · MCP | [![Release](https://img.shields.io/github/v/release/yangdw2024/local-browser-mcp?style=flat-square&label=)](https://github.com/yangdw2024/local-browser-mcp/releases) · [CI](https://github.com/yangdw2024/local-browser-mcp/actions) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24932732.svg)](https://doi.org/10.5281/zenodo.24932732) |
| [**omni-desktop-mcp**](https://github.com/yangdw2024/omni-desktop-mcp) | Windows UIA tree-diff + dual OCR + background-first desktop automation MCP & Antigravity Sidecar (macOS/Linux experimental) | Python · Win32 UIA | [![Release](https://img.shields.io/github/v/release/yangdw2024/omni-desktop-mcp?style=flat-square&label=)](https://github.com/yangdw2024/omni-desktop-mcp/releases) · [CI](https://github.com/yangdw2024/omni-desktop-mcp/actions) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24932744.svg)](https://doi.org/10.5281/zenodo.24932744) |
| [**evolve-os**](https://github.com/yangdw2024/evolve-os) | Local multi-island MAP-Elites code evolution engine with Docker/container sandbox, micro-dollar ledger & holdout-gated rollback | Rust · SQLite WAL | [![Release](https://img.shields.io/github/v/release/yangdw2024/evolve-os?style=flat-square&label=)](https://github.com/yangdw2024/evolve-os/releases) · [CI](https://github.com/yangdw2024/evolve-os/actions) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24932709.svg)](https://doi.org/10.5281/zenodo.24932709) |
| [**SealKiln**](https://github.com/yangdw2024/SealKiln) | One-Order-One-Sandbox automated fulfillment kiln with host LLM budget proxy, hardened Docker isolation & two-stage sealed delivery | Python · Docker | [![Release](https://img.shields.io/github/v/release/yangdw2024/SealKiln?style=flat-square&label=)](https://github.com/yangdw2024/SealKiln/releases) · AGPL-3.0 · [CI](https://github.com/yangdw2024/SealKiln/actions) |
| [**mutepilot**](https://github.com/yangdw2024/mutepilot) | Silent-first enterprise group-chat AI agent gateway & governance framework (Feishu, WeCom, DingTalk) with pgvector & HITL approval | TypeScript · pgvector | [![Release](https://img.shields.io/github/v/release/yangdw2024/mutepilot?style=flat-square&label=)](https://github.com/yangdw2024/mutepilot/releases) · MIT · [CI](https://github.com/yangdw2024/mutepilot/actions) |
| [**OmniThread**](https://github.com/yangdw2024/OmniThread) | Local-first universal conversation & AI Agent memory hub with SQLite FTS5, hardened Web UI, CLI & MCP server | Python · SQLite · MCP | [![Release](https://img.shields.io/github/v/release/yangdw2024/OmniThread?style=flat-square&label=)](https://github.com/yangdw2024/OmniThread/releases) · MIT · [CI](https://github.com/yangdw2024/OmniThread/actions) |

---

## Benchmarks, Desktop Utilities & Ecosystem Plugins

- **Live AI Benchmarks**: [**BenchCraft**](https://github.com/yangdw2024/BenchCraft) — Zero-cost, GitHub-native AI benchmark platform with 32 containerized (`--network=none`) tasks & real multi-model submissions (**[Live Leaderboard](https://yangdw2024.github.io/BenchCraft/)**)
- **Desktop, Ops & Localization**: [**LexiPatch**](https://github.com/yangdw2024/LexiPatch) (format-preserving localization & standalone `.exe` patcher) · [**ForgePack**](https://github.com/yangdw2024/ForgePack) (native Rust Win32 `.iss` installer compiler with 10 GB+ spanning) · [**VPSForge**](https://github.com/yangdw2024/VPSForge) (idempotent Ansible + Python CLI VPS provisioning framework with anti-lockout rollback) · [**wbot-lab**](https://github.com/yangdw2024/wbot-lab) (local read-only chat analytics & MCP) · [**AuthLens**](https://github.com/yangdw2024/AuthLens) (local OAuth/login diagnostics extension)
- **Antigravity Marketplace & DSH Plugins**: [**agy-marketplace**](https://github.com/yangdw2024/agy-marketplace) (Antigravity 2.0 plugin marketplace: `agy-local-browser`, `agy-omni-desktop`, `agy-hpc-copilot`, `agy-quantchem-suite`) · [**dsh-silkline**](https://github.com/yangdw2024/dsh-silkline) (mobile E2EE v2 approval PWA) · [**dsh-net-hub**](https://github.com/yangdw2024/dsh-net-hub) (network X-Ray & Mihomo cockpit) · [**dsh-omni-find**](https://github.com/yangdw2024/dsh-omni-find) (non-destructive `CSS.highlights` search) · [**dsh-plugin-marginalia**](https://github.com/yangdw2024/dsh-plugin-marginalia) (side-channel Q&A panel)
- **Literature**: [**osc-papers-daily**](https://github.com/yangdw2024/osc-papers-daily) (organic solar cell paper tracker)

---

## Current Engineering Priorities

- **Focus & Freeze**: Consolidating existing flagships and freezing new public prototypes to prioritize real-world validation and user feedback.
- **Scientific & Protocol Benchmarks**: Advancing `CalChem` numerical accuracy vs. Gaussian 16 / PySCF (TD-DFT, gradients, multi-arch CUDA), expanding `WaveCraft` Multiwfn validation, and publishing reproducible live-upstream `LoomGate` benchmarks.
- **Real-World Research Integration**: Dogfooding the full computational chemistry stack on active organic photovoltaics (OPV) research workflows.
