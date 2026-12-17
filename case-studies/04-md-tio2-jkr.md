---
title: "Case Study — MD TiO₂ + peptide manuscript"
---

# Case Study: Solvophobic Retention of Peptides at a Pentanol-Enriched TiO₂(110) Interface

**Type:** Peer-reviewed manuscript (submitted December 2026)
**Target venue:** SINTA-2 journal (national chemistry / molecular simulation)
**Methods:** GROMACS molecular dynamics, 3 peptides × {clean, pentanol-contaminated} × 3 replicates
**Status:** Submitted — **not yet accepted**; no acceptance claim is made here.

---

## Problem

Whether short peptides adsorb onto rutile TiO₂(110) — and how a contaminated (alcohol-enriched) interface
changes that retention — matters for implant-surface and biointerface chemistry. Prior work had modelled
alcohol contamination on rutile **(100)**, with dodecamer peptides. The open question was whether the
**(110)** surface shows the same behaviour with short, clinically-relevant peptide lengths.

A second, methodological question was equally important: the initial computational setup produced a
**dipole artefact** that would have invalidated the free-energy interpretation.

---

## Approach

A paired clean/contaminated control design with replicated production runs, plus systematic validation of
the simulation setup before any physical interpretation.

| Design element | Detail |
| :--- | :--- |
| Peptide panel | 10 peptides screened at 50 ns; 3 representative peptides (KRSR, RGD, FFF) advanced |
| Production | 3 peptides × {clean, contaminated} × 3 replicates × 100 ns |
| Free energy | Umbrella sampling (25 windows × 10 ns × 3 peptides) → WHAM → PMF per peptide |
| Sensitivity | Charge-scaling (P0) test at 10 ns |
| Validation | Axis-symmetry check (bulk potential drop, z-dipole), water-density consistency, `gmx check` on every trajectory |

### Methodological contribution

The initial slab construction produced two artefacts that were diagnosed and corrected:

1. **Spurious 3D-Ewald dipole** — the PME dipole correction was inappropriate for the periodic slab
   geometry, inflating the apparent surface energy by orders of magnitude for the charged peptides
   (KRSR at +3). Fixed by using `ewald-geometry = 3dc`.
2. **Asymmetric slab** — the `ASE surface(..., layers=3)` construction produced a slab with ~−82 e·nm
   z-dipole and surface Ti5 atoms only on the lower face. Rebuilt as a symmetric O–Ti₂O₂–O trilayer.

Both fixes are reported in Methods/Supplementary as validation controls, not as implementation trivia.

---

## Result

- **Claim calibrated to the evidence.** The final terminology is *solvophobic retention at the
  pentanol-enriched interface* — deliberately **not** "molecular entrapment", because the data show
  longer residence time / contact duration, not confinement.
- **No hydrogen-bond claim.** The geometric analysis did not support it, and the paper does not assert it.
- **Energy terms (LJ-SR, Coulomb-SR, Potential, Pressure, Temperature) are not reported**, because the
  corrected setup makes them non-comparable across the clean/contaminated pair.
- **MinDist is reported as median + contact occupancy**, consistent with the skewed distribution
  documented in [`01-gmx-interface-pipeline`](01-gmx-interface-pipeline.md).
- **Initial-placement wording corrected**: peptides are described as "positioned near the slab, approached
  during equilibration" — the earlier "attached from t=0" phrasing was withdrawn because it was inferred
  from the final frame only.

---

## What I'd do differently

- **Run the axis-symmetry and bulk-potential checks as part of the production workflow from day one**,
  rather than as a post-hoc audit — they would have caught the slab asymmetry before compute was spent.
- **Increase the replicate count for the co-localisation block**, where one condition currently relies on a
  single replicate and is therefore relegated to Supplementary.
- **Build a machine-readable claim-to-data table** so every statement in the manuscript maps to a specific
  output file — the approach I later applied in the `gmx-interface-pipeline` pipeline.

---

## Links

- **Manuscript status:** submitted, December 2026 (venue review pending)
- **Related tooling:** [`gmx-interface-pipeline`](https://github.com/latifarxrf/gmx-interface-pipeline) —
  the pipeline built to standardise exactly this class of analysis
- **Internal records:** `brain/projects/archive/md-tio2-jkr.md` (T1-restricted; not published here)
