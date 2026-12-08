# TIA Portal V21 engineering archive — integrity and distribution review

**Submitted file:** `Robotic_CNC_Cell_Final.zap21`  
**Received:** 2026-12-08  
**SHA-256:** `13bc8e9bf69dc2d49895dfcc9745d539bc12b17d5bdcdc748418d9cdae05cfc6`

## Offline structural checks

| Test | Result |
|---|---|
| ZIP archive readable | Passed |
| ZIP integrity (`testzip`) | Passed, no corrupt member found |
| Member count | 110 |
| Embedded historical `Backup/*.zap21` archives | 9 |
| `ProjectInfo.txt` minimum version | TIA Portal V21.0 |
| `ProjectInfo.txt` last-used version | TIA Portal V21 Update 1 |
| Used product | STEP 7 Professional V21 |
| Used product | WinCC Unified V21 Update 1 |
| Extractable `src/*.scl`/UDT/DB text exports | Not present |

**Integrity is not reproducibility.** These metadata checks cannot validate PLC code behavior, current HMI configuration, compilation, machine safety, or a full project restore. The archive has not been opened in TIA Portal as part of this audit.

## Distribution decision

The raw archive remains **out of the public branch** while the nested backups and runtime/device metadata are inspected, and while a clean restore remains unverified. The repository `.gitignore` intentionally excludes `*.zap21` and `*.ap21`.

The archived project can later be offered as a manually reviewed, versioned GitHub release asset, together with the checksum and supported TIA version. Do not remove historical backups from the archive without reopening and re-archiving the engineering project in TIA Portal.

## PLC source code release

A native TIA project archive is a restorable engineering artifact, **not an equivalent to a human-readable SCL export**. Obtain `FB_CellController`, `FB_RobotInterface`, `FB_RobotSimulator`, `FB_CNCController`, `FB_CNCSimulator`, UDT/DB declarations, and any relevant OB/FC logic by exporting them from the saved final project. Do not claim existing `plc/baseline_v1.0/` or `plc/v1.1_reference/` files are authoritative v1.2 source.

## Industrial qualification

This is a software-simulated cell. Safety-rated interlocks, field devices, independent FAT/SAT and physical machinery have not been validated.
