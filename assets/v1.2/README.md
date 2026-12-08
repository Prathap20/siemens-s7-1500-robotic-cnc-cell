# v1.2 curated simulation evidence

**Status:** 21 curated, original operator-supplied screenshots packaged for upload. **The image files are not yet committed to this branch.** This index documents filenames and avoids broken links before binary upload.

## HMI screens

| ID | Filename | What it shows |
|---|---|---|
| HMI-01 | `hmi/hmi-01-production-overview.webp` | Production Overview and cell controls |
| HMI-02 | `hmi/hmi-02-automatic-production.webp` | Auto mode, target and batch values |
| HMI-03 | `hmi/hmi-03-robot-monitoring.webp` | Robot state and handshake diagnostics |
| HMI-04 | `hmi/hmi-04-cnc-diagnostics.webp` | CNC status and fault diagnostics |

## Test and implementation evidence

The following files belong in `assets/v1.2/validation/`:

| Test / subject | Image filename |
|---|---|
| HMI compile | `compile-0-errors-0-warnings.webp` |
| Batch initialization | `batch-start-plc-watch-table.png` |
| Automatic production in progress | `batch-running-hmi.webp` |
| Target completion | `batch-target-complete.png` |
| Stop After Cycle | `stop-after-cycle-result.png` |
| Clear Stop | `clear-stop-idle-result.png` |
| CNC fault trigger SCL | `cnc-fault-injection-scl.png` |
| Injected fault PLC watch table | `fault-injection-plc.png` |
| CNC fault diagnostics | `fault-cnc-diagnostics.webp` |
| Cell fault overview | `fault-cell-overview.webp` |
| Recovery watch table | `fault-reset-recovery-watch-table.png` |
| Recovered CNC diagnostics | `fault-reset-recovery-cnc-diagnostics.webp` |
| Manual cycle active green START | `manual-cycle-running-start-green.webp` |
| Manual cycle completed overview | `manual-cycle-finished-overview.webp` |
| Manual cycle final watch table | `manual-cycle-final-watch-table.webp` |
| Cycle-complete tag assignment | `cycle-completion-display-tag.png` |
| Symbolic cycle-complete list | `symbolic-cycle-complete-text-list.webp` |

## Provenance and completeness

- Source: screenshots shared during live v1.2 PLC/HMI simulation and configuration sessions.
- Original uploads: no edits or annotations were applied to the curated copies.
- Curated screenshot bundle: 21 files, ~1.0 MB uncompressed; contains CSV with original filenames and SHA-256 checksums.
- Earlier complete evidence archive: 242 originals. **Not recommended for publication** without separate review; it includes troubleshooting/session screenshots.
- The authoritative Siemens engineering archive is separate, not included in the screenshot bundle.

## Publishing the screenshot evidence

1. Download `Robotic_CNC_Cell_v1.2_Evidence_For_GitHub.zip` from the ChatGPT deliverable.
2. Extract into the root of `feature/v1.2-hmi-validation`; it includes `assets/v1.2/hmi/`, `assets/v1.2/validation/` and `assets/v1.2/EVIDENCE_MANIFEST.csv`.
3. Check all screenshots for sensitive data. Commit the reviewed images and manifest to the feature branch.
4. Update this index to actual image links and verify the rendering in the pull request before merging.

**Limitations:** Screenshots support observed software simulation states, not field wiring, safety compliance, real machine operation or measured cycle-time performance.
