---
title: "Farhan Nur Huda"
subtitle: "Nanotechnology & Materials Engineering · Scientific Data Pipelines"
description: "Portfolio engineering: reproducible pipelines for interfacial molecular dynamics and FAIR experimental characterization data."
---

# Farhan Nur Huda

**Nanotechnology & Materials Engineering · Scientific Data Pipelines & Computational Materials**

I build reproducible Python data pipelines that bridge physical materials engineering with modern data
practices — turning raw molecular dynamics trajectories, characterization instrument exports, and
experimental campaigns into validated datasets and publication-grade diagnostics.

Based in Surabaya, Indonesia (GMT+7). Open to R&D collaborations, materials/scientific-data roles,
and graduate research opportunities.

---

## Focus Areas

| Area | What I build |
| :--- | :--- |
| **Computational Materials & MD Automation** | Modular parsers, distribution-aware interfacial statistics, automated multi-replica visualisation. |
| **Experimental Characterization Data Plumbing** | Heterogeneous lab exports (XRD, FTIR/Raman, DSC/TGA, microscopy) → schema-validated, FAIR-ready datasets. |
| **Small-Data R&D & Process–Structure–Property Analytics** | Data contracts, uncertainty-aware modelling, reproducible QC for low-N materials workflows. |
| **Native Desktop Product Engineering** | Small-footprint Windows apps in Rust with Direct2D, offline-first by default. |

---

## Proof Points

1. **Shipped a reproducible multi-replica interfacial MD pipeline** — Python, 12/12 pytest, CI on Python
   3.10 & 3.12, publication-grade 300 DPI figures, 100% synthetic/NDA-safe data.
2. **Delivered a peer-review manuscript** on peptide retention at a TiO₂(110)/pentanol interface —
   submitted to a SINTA-2 journal (December 2026).
3. **Built and security-audited a native Windows app** in Pure Rust (Direct2D/DirectComposition) —
   785 KB binary, 48.8 MB working set at runtime, 0 TCP/0 UDP sockets, full pre-release audit with
   11/11 automated quality gates and SBOM verification.

---

## Featured Work

### 1. `gmx-interface-pipeline` — Interfacial MD analysis pipeline
[![CI](https://github.com/latifarxrf/gmx-interface-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/latifarxrf/gmx-interface-pipeline/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)

Automated extraction, distribution-aware aggregation, and publication-grade visualisation for
multi-replica GROMACS `.xvg` trajectories at molecule–oxide interfaces.

- Grace-format parser handling comments, `@` directives, `&` multi-set breaks, Fortran exponents
- Production-window metrics: RMSD mean/SD, MinDist **median + IQR**, direct **contact occupancy**, z-density integral
- Paired `cosolvent − clean` deltas across replicates
- 54-file deterministic synthetic dataset (`seed=42`) — no client or NDA data

→ [Repository](https://github.com/latifarxrf/gmx-interface-pipeline) ·
[Case study](case-studies/01-gmx-interface-pipeline.md)

### 2. Laviz Notch — Native Windows top-notch HUD (Pure Rust)

A Windows 11/10 always-on-top notch HUD built with `windows` crate + Direct2D / Direct3D 11 /
DirectComposition / DirectWrite, optimised for a 15–35 MB idle footprint and offline-first operation.

- Media (SMTC + LRCLIB opt-in), Control Center with WASAPI audio mixer, bilingual settings, tray,
  multi-monitor, fullscreen auto-hide, floating lyrics
- Pre-release security audit: dependency advisories, unsafe-block linting, PE hardening checks,
  embedded SBOM (`cargo auditable`), runtime smoke test — **11/11 gates PASS**
- 785 KB release binary · 48.8 MB working set · **0 TCP / 0 UDP** observed at runtime

→ [Case study](case-studies/03-laviz-notch.md)

### 3. MD TiO₂ + peptide manuscript — interfacial retention study

Molecular-dynamics study of short-peptide retention at a rutile TiO₂(110) surface under a
pentanol-enriched interface, using paired clean/contaminated control systems with
n = 3 replicates and careful claim calibration.

- Manuscript submitted to a SINTA-2 journal, December 2026
- Key methodological contribution: diagnosing and correcting a 3D-Ewald dipole artefact and
  rebuilding an asymmetric slab into a symmetric, validated one

→ [Case study](case-studies/04-md-tio2-jkr.md)

---

## Roadmap

The next 12 months are documented publicly — three flagship pillars, four quarterly gates, and
explicit revenue targets.

- **Pillar 1 — Computational:** `gmx-interface-pipeline` *(live)*
- **Pillar 2 — Experimental/FAIR:** `mat-char-fair` — multi-vendor XRD/FTIR/DSC parsing, schema
  validation, FAIR export *(planned)*
- **Pillar 3 — Small-data R&D:** `mat-formulation-opt` — Process–Structure–Property pipelines with
  uncertainty-aware optimisation *(planned)*

→ [Public roadmap](roadmap/12-month-roadmap.md)

---

## Technical Stack

- **Languages:** Python (NumPy, Pandas, SciPy, Matplotlib), SQL, Bash, Rust (Windows/Win32),
  TypeScript
- **Scientific & data:** GROMACS, DuckDB, Parquet, Pydantic, pytest, GitHub Actions
- **Native Windows:** Rust `windows` crate, Direct2D, DirectComposition, DirectWrite, WASAPI, WIC

---

## Contact

- **Email:** farhan.nur.huda-2024@ftmm.unair.ac.id
- **GitHub:** [@latifarxrf](https://github.com/latifarxrf)
- **LinkedIn:** [linkedin.com/in/farhan-nur-huda](https://www.linkedin.com/in/farhan-nur-huda/)
- **Location:** Surabaya, East Java, Indonesia
