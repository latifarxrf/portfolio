---
title: "Case Study — mat-char-fair"
status: planned
---

# Case Study: `mat-char-fair` — FAIR Experimental Characterisation Data

**Repository:** planned — <https://github.com/latifarxrf/mat-char-fair>
**Status:** **Planned (Q2)** — this case study is a placeholder for the intended scope, not a
description of finished work. It will be rewritten with real numbers once the project ships.

---

## Intended problem

Materials characterisation arrives as instrument exports: XRD scans, FTIR/Raman spectra, DSC/TGA traces,
and microscopy images — each with its own vendor dialect, column naming, units, and metadata layout.
Merging them into a single dataset for modelling is manual, error-prone, and rarely reproducible. The
result is that experimental data stays trapped in per-lab folders instead of becoming comparable,
queryable, and FAIR.

## Intended scope

- **Multi-vendor parsers** for XRD, FTIR/Raman, and DSC/TGA exports (+ optional SEM metadata)
- **Schema validation** with Pydantic: units, ranges, required columns, calibration metadata
- **FAIR export** to Parquet and JSON with a stable, documented schema
- **Automated QC**: baseline correction, multi-peak fitting, and outlier flags
- **CLI** with deterministic, logged runs

## Intended output

- Published package on PyPI
- Release tag + Zenodo DOI
- Synthetic multi-vendor fixtures so the repository stays NDA-safe and testable without client data

---

*Placeholder — to be replaced with a completed case study including measured results.*
