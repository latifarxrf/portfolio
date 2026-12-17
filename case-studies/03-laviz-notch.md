---
title: "Case Study — Laviz Notch"
---

# Case Study: Laviz Notch — Native Windows Notch HUD

**Repository:** private (portfolio case study; source available on request)
**Stack:** Rust (2021 edition), `windows` crate 0.61, Direct2D / Direct3D 11 / DirectComposition /
DirectWrite / DWM / WASAPI / WIC, WinRT SMTC
**Status:** Phase 1 complete · pre-release security audit PASSED (11/11 automated gates)
**Binary:** 785,408 bytes (x64 PE32+) · 48.8 MB working set at runtime

---

## Problem

Top-notch HUD utilities on Windows are commonly Electron or WebView-based: large binaries, hundreds of
megabytes of resident memory, and a persistent browser runtime that keeps network and telemetry surfaces
open even when the feature set is entirely local.

The goal was a **single native executable** that stays resident at low cost, renders a premium
"obsidian glass" interface with the Windows graphics stack, and does not open a socket unless the user
explicitly enables an online feature.

---

## Approach

A Cargo workspace with four crates, built entirely against the Windows API surface via `windows` crate
bindings — no browser engine, no cross-platform GUI toolkit, no runtime dependency beyond the OS.

| Crate | Role |
| :--- | :--- |
| `laviz-core` | Domain models and trait boundaries (media, control centre, lyrics, settings) — pure Rust, host-testable |
| `laviz-sys` | Win32/COM/WinRT backends: SMTC media session, WASAPI endpoint volume + peak metering, global hotkeys, display/monitor enumeration, WIC imaging |
| `laviz-ui` | Direct2D/DirectComposition renderer — notch shell, now-playing card, artwork decoding, waveform meter, vector icons, hover/press feedback, bilingual typography |
| `laviz-app` | Application shell: window lifecycle, tray, event pump, 80 ms peak polling while the Media tab is active |

### Engineering decisions worth noting

- **Audio metering via `IAudioMeterInformation::GetPeakValue`**, polled every 80 ms only while the Media
  tab is visible — a 26-bar waveform meter without a dedicated render thread.
- **Artwork through WIC**, cached by content hash, with a vector fallback glyph when no image exists.
- **27 vector icons drawn as Direct2D primitives**, so the UI carries no icon-font or bitmap dependency.
- **Pointer state tracked in `UiState`** (`pointer`, `press_ttl` with a 140 ms decay) so hover and press
  feedback are deterministic and unit-testable.
- **Privacy by construction:** no sockets are opened unless an online module (e.g. LRCLIB lookup) is
  explicitly enabled — verified at runtime.

---

## Result

### Pre-release security audit

The full audit is documented in `docs/SECURITY_AUDIT.md` (dependency, unsafe/Win32, binary PE, runtime/privacy,
features). The automated gate `scripts/qa-check.sh` passes **11/11**:

1. Unit tests — `laviz-core`, `laviz-sys`, `laviz-ui`
2. `cargo check` — host
3. `cargo check` — `x86_64-pc-windows-gnu`
4. Release build for Windows (PE32+ x86-64)
5. `cargo clippy` — host
6. `cargo clippy` — Windows target, with `clippy::undocumented_unsafe_blocks = "deny"` and
   `unsafe_op_in_unsafe_fn = "deny"`
7. `cargo deny check` — advisories, bans, licences, sources
8. `cargo audit` — RustSec, 0 vulnerabilities
9. `cargo auditable` — embedded SBOM section `.dep-v0` verified present in the binary

### Runtime verification (deployed binary)

| Check | Result |
| :--- | :--- |
| Process starts and stays alive | PASS (no early exit) |
| Window visible | PASS (`LavizNotchWindow`, `Responding=True`) |
| Working set | 48.8 MB |
| TCP sockets | **0** |
| UDP sockets | **0** |
| Crash log | none created |
| Binary hardening (`winchecksec`) | ASLR, High Entropy VA, DEP/NX, SEH, Isolation — all Present |
| Accessibility scan (AxeWindowsCLI) | 0 errors |

### Fixes closed during the audit

- **Startup panic on multi-interface systems** — the audio endpoint enumeration path assumed a single
  default device; now handles device lists safely (fix confirmed in the final release candidate).
- **Every `unsafe` block carries a `SAFETY` comment**, enforced at lint level rather than by convention.
- **SBOM is embedded in the shipped binary** via `cargo auditable`, so the artefact can be audited without
  access to the build environment.

---

## What I'd do differently

- **A proper accessibility test harness** (keyboard traversal + screen-reader announcement) rather than
  relying on the Axe scan alone.
- **Per-endpoint peak metering with device-change subscriptions**, so the waveform reflects the actual
  default device after a hot-swap without waiting for the next poll cycle.
- **Shipping a signed build earlier in the process.** The MSIX package was rebuilt unsigned for Store
  submission, which meant the signing identity was only settled near the end.

---

## Links

- **Audit report:** `docs/SECURITY_AUDIT.md` (§1–§13)
- **QA gate:** `scripts/qa-check.sh` — 11/11 PASS
- **MSIX packaging:** `docs/MSIX_PACKAGING.md`
- **Blueprint:** `docs/BLUEPRINT.md`
