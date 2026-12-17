# Portfolio — Farhan Nur Huda

Public engineering portfolio: reproducible scientific data pipelines, computational materials, and
native product engineering.

- **Live site:** <https://latifarxrf.github.io/portfolio/>
- **Structure:** `index.md` (hero + proof points) · `case-studies/` · `writing/` · `roadmap/` · `assets/`

## Case studies

| File | Domain | Status |
| :--- | :--- | :--- |
| [`01-gmx-interface-pipeline.md`](case-studies/01-gmx-interface-pipeline.md) | Interfacial molecular dynamics analysis pipeline | Live, 12/12 tests, CI green |
| [`02-mat-char-fair.md`](case-studies/02-mat-char-fair.md) | FAIR experimental characterisation data | Planned (Q2) |
| [`03-laviz-notch.md`](case-studies/03-laviz-notch.md) | Native Windows app in Rust (Direct2D) | Phase 1 shipped, audit passed |
| [`04-md-tio2-jkr.md`](case-studies/04-md-tio2-jkr.md) | TiO₂/peptide interfacial MD manuscript | Submitted |

## Local preview

```bash
# Any static-file server works; the site is plain Markdown + YAML front matter.
python3 -m http.server 8080
```

## Deployment

GitHub Actions deploys `main` to GitHub Pages (`.github/workflows/pages.yml`).

## Licence

MIT — see [LICENSE](LICENSE). Figures and code excerpts are reused under the licences of their
respective upstream projects (all listed in each case study).
