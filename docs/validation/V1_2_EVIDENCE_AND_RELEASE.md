# v1.2 evidence and release checklist

## Evidence provenance

The December 8, 2026 tests were captured in operator-provided images. A dedicated, checksum-indexed ZIP now contains all **21 curated original screenshots** in the exact repository directory structure, while the separate original archive contains **242 images**. **The 21 screenshots and checksum CSV are now committed to this branch**; see [curated evidence index](../../assets/v1.2/README.md). Do not depict generic internet images as project screenshots.

Recommended image locations after privacy review:
- `assets/v1.2/hmi/`: four completed Runtime screen captures.
- `assets/v1.2/validation/`: PLC watch tables for batch completion, stop after cycle, fault, recovery and manual cycle.
- `assets/v1.2/README.md`: screenshot inventory and test IDs.

## Engineering archive

The project owner provided `Robotic_CNC_Cell_Final.zap21` (~24 MB). An offline ZIP integrity check passed, and `ProjectInfo.txt` confirms TIA Portal V21 Update 1 and WinCC Unified V21 Update 1. See [archive integrity and distribution audit](../releases/V1_2_ARCHIVE_AUDIT.md). **This is metadata validation only**, not a TIA restore/recompile.

The archive contains multiple legacy `Backup/*.zap21` entries and other embedded resources. Before publication, review it for unnecessary backups, credentials, personal metadata, and distribution constraints. The repository currently ignores `*.zap21`; the binary is **not included** in this PR.

## Acceptance checklist

- [x] PLC in RUN; HMI compilation 0 errors / 0 warnings.
- [x] New 3-part automatic batch reached target and stopped.
- [x] Stop After Cycle stopped production below target.
- [x] CLEAR STOP responded immediately after HMI event correction (operator observed, latency not measured).
- [x] CNC machining fault 106 propagated to cell error 402.
- [x] Reset restored Ready and cleared faults; good count preserved.
- [x] Manual cycle advanced PartsCompleted from 7 to 8, with START button blue → green → blue.
- [x] 21 curated operator-provided screenshots and checksum CSV committed to the repository.
- [ ] Exact authoritative v1.2 SCL, UDT and DB export attached.
- [ ] Clean restore and repeated testing on officially supported Siemens OS.
- [ ] Hardware, safety-related and commissioning acceptance (out of scope).

**Release characterization:** simulation-validated development project. Not industrially certified or production ready.
