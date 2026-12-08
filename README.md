# Robotic CNC Machine Tending Cell

**Siemens S7-1500 · TIA Portal V21 · WinCC Unified · SCL · S7-PLCSIM**

[![Auf Deutsch lesen](https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA-Deutsch-1f6feb?style=for-the-badge)](README.de.md)

[![Release](https://img.shields.io/badge/version-v1.2.0%20candidate-blue)](RELEASE_NOTES_v1.2.md) ![Scope](https://img.shields.io/badge/scope-software%20simulation-informational) ![Hardware](https://img.shields.io/badge/physical%20cell-not%20tested-lightgrey)

A **software-simulated robotic CNC machine-tending cell**, developed with a Siemens S7-1500 controller and four WinCC Unified operator screens. A supervisory state machine coordinates virtual robot handling and CNC machining, tracks production, and manages controlled stopping, injected faults, and operator-initiated recovery.

> **Engineering scope:** The robot and CNC machine are implemented as simulation function blocks. This repository demonstrates PLC/HMI design and software functional tests; it does **not** represent a safety-rated controller, commissioned industrial machine, formal FAT/SAT, or validation of physical robot/CNC hardware.

## HMI — four implemented screens

| Production overview | Automatic production |
|:---:|:---:|
| [![Production overview](assets/v1.2/hmi/hmi-01-production-overview.webp)](assets/v1.2/hmi/hmi-01-production-overview.webp) | [![Automatic production](assets/v1.2/hmi/hmi-02-automatic-production.webp)](assets/v1.2/hmi/hmi-02-automatic-production.webp) |
| Ready / Busy / Fault, cumulative counters, manual Start and Reset | Mode selection, target quantity, batch count, controlled stop |

| Robot monitoring | CNC diagnostics |
|:---:|:---:|
| [![Robot monitoring](assets/v1.2/hmi/hmi-03-robot-monitoring.webp)](assets/v1.2/hmi/hmi-03-robot-monitoring.webp) | [![CNC diagnostics](assets/v1.2/hmi/hmi-04-cnc-diagnostics.webp)](assets/v1.2/hmi/hmi-04-cnc-diagnostics.webp) |
| Job/state readback, handshake and interface fault lamps | Machine status, numerical fault codes, cycle completion |

See the [HMI guide](hmi/README.md) and [full 21-image evidence index](assets/v1.2/README.md).

## What the simulation demonstrates

- **Supervisory sequencing:** `FB_CellController` coordinates robot load/unload and CNC operations through dedicated interfaces and simulator function blocks.
- **Automatic batching:** mode selection, configurable good-part target, cumulative and per-batch counters, and `TargetReached` feedback.
- **Controlled interruption:** `StopAfterCycle` completes the active simulated part and prevents the next automatic repetition; `Clear Stop` releases the request.
- **Fault handling:** deterministic CNC machining fault injection (code **106**) propagates to cell error **402**, halts the automatic sequence, and is followed by operator-controlled reset/recovery.
- **Operator interface:** four live WinCC Unified screens with PLC-linked numeric diagnostics, status lamps, start/reset commands, and verified Busy-dependent Start Cycle coloring.

## Architecture

```mermaid
flowchart TB
  HMI["WinCC Unified PC Runtime<br/>Four operator screens"] <-->|"PLC tags"| CELL["S7-1500 / FB_CellController<br/>Batching, states, faults"]
  CELL <--> RI["FB_RobotInterface"]
  RI <--> ROB["FB_RobotSimulator"]
  CELL <--> CI["FB_CNCController"]
  CI <--> CNC["FB_CNCSimulator"]
  SIM["DB_SimControl<br/>test-only fault injection"] --> CNC
```

**Simulation boundary:** Robot/CNC motion is modeled in software. `DB_CNCIO.Command.RobotClear` is a **manual simulation permissive**, not a safety-rated clearance or interlock. [Architecture details](docs/architecture/V1_2_ARCHITECTURE.md) · [Signal and control notes](docs/architecture/CONTROL_AND_SIGNALS.md).

## Verified functional tests — 8 December 2026

| Test | Recorded outcome | Evidence |
|---|---|---|
| New automatic batch, target 3 | Cumulative good **3 → 6**, batch **0 → 3**, target reached, automatic stop | [Watch table](assets/v1.2/validation/batch-target-complete.png) |
| Stop After Cycle, target 10 | Completed one part; cumulative **6 → 7**, batch **1/10**, stopped below target | [Result](assets/v1.2/validation/stop-after-cycle-result.png) |
| Simulated CNC fault | CNC **106**, cell error **402**, supervisor state **900** | [CNC diagnostics](assets/v1.2/validation/fault-cnc-diagnostics.webp) |
| Fault reset and recovery | Codes and faults cleared; cell returned to Ready; good parts preserved; rejects = **1** | [Recovery](assets/v1.2/validation/fault-reset-recovery-watch-table.png) |
| Single manual cycle | Good parts **7 → 8**, START background **blue → green → blue**, Ready restored | [Running](assets/v1.2/validation/manual-cycle-running-start-green.webp) · [Completed](assets/v1.2/validation/manual-cycle-finished-overview.webp) |

The HMI and PLC compilation and live tag behavior were observed in the local simulated environment. The results are **observations**, not instrumented timing, safety verification, or a formally independent test campaign. [Full test matrix](docs/validation/V1_2_VALIDATION.md) · [Evidence and release checklist](docs/validation/V1_2_EVIDENCE_AND_RELEASE.md).

## Technologies

| Layer | Tooling |
|---|---|
| PLC | Siemens S7-1500 CPU 1516-3 PN/DP, SCL, TIA Portal V21 Update 1 |
| Local PLC simulation | Standard S7-PLCSIM V21 |
| Operator interface | WinCC Unified PC Engineering/Runtime V21 Update 1 |
| Plant models | PLC robot and CNC simulator FBs (no physical equipment) |
| Testing | Online watch table `WT_HMI_Test`, HMI Runtime, software fault injection |

Earlier v1.1 development tests used **S7-PLCSIM Advanced V8 Update 1**; these environments should not be conflated.

## Repository map and provenance

| Path | Purpose |
|---|---|
| [`hmi/`](hmi/README.md) | Screen-by-screen operator interface guide |
| [`plc/`](plc/README.md) | PLC blocks and **version-labeled** exported/reference source |
| [`assets/v1.2/`](assets/v1.2/README.md) | Four HMI captures, 17 test/configuration captures, SHA-256 manifest |
| [`docs/architecture/`](docs/architecture/README.md) | Control architecture and signal ownership |
| [`docs/validation/`](docs/validation/README.md) | v1.2 test results, evidence, and limitations |
| [`docs/setup/`](docs/setup/README.md) | Local simulation prerequisites and reproduction procedure |
| [`docs/releases/`](docs/releases/README.md) | Release history and archive audit |
| [`tia-archive/`](tia-archive/README.md) | Private archive policy and verification status |

**Source provenance:** `plc/baseline_v1.0/` is the published v1.0 external SCL source. `plc/exported/PLC_CNC_Cell_v1.1_Complete_Source_Export.scl` is an available v1.1 combined SCL file; it is **not asserted to be identical to the downloaded v1.2 PLC program**. The latest authoritative v1.2 external source has not been separately exported. The submitted final `.zap21` project archive passed offline ZIP checks but has **not** been restored or compiled independently. [Archive audit](docs/releases/V1_2_ARCHIVE_AUDIT.md).

## Reproduce / review

Follow [v1.2 simulation setup](docs/setup/REPRODUCE_V1_2.md) for a bounded, best-effort local replay procedure. A clean restore has **not** been independently demonstrated. A review of safety interfaces, commissioning, licensing, credentials, and machine-specific protective measures is needed before any use beyond the virtual cell.

## Version history

- **v1.0.0:** Published original robot/CNC simulation baseline — [release](https://github.com/Prathap20/siemens-s7-1500-robotic-cnc-cell/releases/tag/v1.0.0).
- **v1.1:** Automatic production and two-screen HMI development milestone; earlier evidence and code preserved.
- **v1.2.0 candidate:** Four-screen HMI and local software-simulation validation, pending final release tagging.

[Changelog](CHANGELOG.md) · [v1.2 release notes](RELEASE_NOTES_v1.2.md) · [Documentation index](docs/README.md) · [Roadmap](docs/ROADMAP.md)

*Siemens trademarks identify the engineering tools used; no Siemens endorsement is implied.*
