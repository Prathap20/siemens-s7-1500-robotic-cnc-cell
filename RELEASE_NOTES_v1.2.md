# v1.2.0 — Four-screen WinCC Unified CNC cell simulation

**Validation date:** 8 December 2026  
**Release scope:** Simulation-validated software milestone. No physical machinery, formal FAT/SAT or safety certification is claimed.

## Included

- Four WinCC Unified screens: Production Overview, Automatic Production, Robot Monitoring, CNC Diagnostics.
- Fixed robot/CNC numeric process-value mappings, lamp animations and CycleComplete indication.
- Manual Start Cycle button color transitions based on `DB_CellTest.Busy`.
- Mouse interaction corrections to Start Production and Clear Stop operator controls.
- Local Siemens TIA Portal V21 Update 1, **standard S7-PLCSIM V21** and WinCC Unified PC Runtime V21 Update 1.
- Twenty-one curated operator-provided images with SHA-256 evidence manifest.

## Observed test highlights

| Test | Outcome |
|---|---|
| New automatic target-three batch | Cumulative good **3 → 6**; batch **0 → 3**; TargetReached TRUE |
| Stop After Cycle, target ten | Cumulative good **6 → 7**, batch **1/10**, AutoRunning FALSE |
| Injected simulated CNC fault | CNC fault **106**, cell error **402**, supervisor StateOut **900** |
| Operator reset/recovery | Codes cleared; Ready TRUE; good parts stayed 7; rejected parts 1 |
| Single manual cycle | Good parts **7 → 8**, START CYCLE blue → green → blue |

[Full test matrix](docs/validation/V1_2_VALIDATION.md) · [HMI screenshots](hmi/README.md) · [Architecture](docs/architecture/V1_2_ARCHITECTURE.md)

## Reproducibility and boundaries

The supplied final `.zap21` project was checked for ZIP structure and Siemens version metadata but **was not independently restored or compiled**. Human-readable `v1.1` combined SCL is available; **the authoritative final v1.2 external SCL/DB/UDT export is not yet committed**. A reviewed TIA archive is not included as a public release asset.

The virtual robot and CNC do not demonstrate safety-rated field interlocks, machinery guarding or industrial commissioning. `RobotClear` is a simulation-only permissive. No Siemens endorsement is implied.
