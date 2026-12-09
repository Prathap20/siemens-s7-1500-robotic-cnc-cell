# Robotic CNC Machine Tending Cell

**Siemens S7-1500 · TIA Portal V21 · WinCC Unified · SCL · S7-PLCSIM**

[![Auf Deutsch lesen](https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA-Deutsch-1f6feb?style=for-the-badge)](README.de.md)

[![Release](https://img.shields.io/badge/version-v1.2.0-blue)](RELEASE_NOTES_v1.2.md) ![Scope](https://img.shields.io/badge/scope-software%20simulation-informational) ![Hardware](https://img.shields.io/badge/physical%20cell-not%20tested-lightgrey)

A **software-simulated robotic CNC machine-tending cell**, developed with a Siemens S7-1500 controller and four WinCC Unified operator screens. A supervisory state machine coordinates virtual robot handling and CNC machining, tracks production, and manages controlled stopping, injected faults, and operator-initiated recovery.

> **Engineering scope:** The robot and CNC machine are implemented as simulation function blocks. This repository demonstrates PLC/HMI design and software functional tests; it does **not** represent a safety-rated controller, commissioned industrial machine, formal FAT/SAT, or validation of physical robot/CNC hardware.

## At a glance

| Engineering area | Implemented and documented |
|---|---|
| Cell supervision | `FB_CellController` state machine with manual/automatic sequencing, fault status and production counters |
| Robot coordination | `FB_RobotInterface` with request/accept/busy/done/acknowledge handshake, job and sequence identifiers, and timeout detection |
| CNC coordination | `FB_CNCController` supervises virtual door, chuck, workpiece load/unload and machining phases |
| Automatic production | Latched good-part target, cumulative/batch counting, target completion and Stop After Cycle |
| Fault recovery | Injected CNC fault **106**, cell error **402**, operator reset and simulated removal/accounting of a rejected part |
| Visualization | Four WinCC Unified screens: production, automatic mode, robot diagnostics and CNC diagnostics |
| Evidence | Local S7-PLCSIM V21 and WinCC Unified test captures, with 21 curated screenshots and checksums |

**Source and test distinction:** The detailed code-level workflows below are supported by the committed **v1.1 combined SCL export**. The four-screen HMI and stated production/fault outcomes are supported by **v1.2 Runtime and watch-table screenshots**. A byte-for-byte match between the v1.1 export and the final v1.2 PLC download has **not** been established.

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

### Core PLC modules

| Module | Responsibility |
|---|---|
| `FB_CellController` | Supervises cell states, issues virtual load/unload requests, manages automatic batches, counters and recovery |
| `FB_RobotInterface` | Converts requested jobs into a transaction-aware robot command/status handshake and detects missing/stale responses |
| `FB_RobotSimulator` | Models simulated robot readiness, job acceptance, execution, completion and safe-position feedback |
| `FB_CNCController` | Coordinates CNC door/chuck operations, loading/unloading, machining completion and scrap recovery |
| `FB_CNCSimulator` | Models virtual door, chuck, workpiece and machining status, timers and selectable fault injection |

The cell-level logic is separated from the simulated equipment models so supervisory transitions depend on feedback instead of assuming instant execution. The original source includes watchdogs for relevant interface and recovery waits.

## Machine-tending operating sequence

The following sequence is summarized from the **v1.1 SCL** (`FB_CellController` and `FB_CNCController`), not from recorded physical motion. Job **10** requests robot loading; job **20** requests robot unloading.

```mermaid
flowchart TD
    A["IDLE / Ready"] --> B{"START edge and simulated<br/>subsystems ready?"}
    B -->|No| X["Cell fault / rejected start"]
    B -->|Yes| C["Start CNC controller cycle"]
    C --> D["CNC opens door / requests loading"]
    D --> E{"Door open, chuck released,<br/>robot ready?"}
    E -->|No / watchdog| X
    E -->|Yes| F["Robot job 10: load workpiece"]
    F --> G["LoadComplete to CNC controller"]
    G --> H["Clamp chuck, close door,<br/>simulate machining"]
    H --> I{"Machining completed<br/>without fault?"}
    I -->|Fault| X
    I -->|Yes| J["Open door / release chuck"]
    J --> K["Robot job 20: unload workpiece"]
    K --> L["UnloadComplete / CNC Done"]
    L --> M["Increment cumulative good counter"]
    M --> N{"Auto mode active, target<br/>not reached, no stop?"}
    N -->|Yes| O["Wait for next-cycle readiness"]
    O --> C
    N -->|No| P["Return to IDLE / Ready"]
    X --> Q["Operator-directed recovery"]
```

This overview intentionally omits internal intermediate steps and watchdog details. The real machine would require independently designed safety interfaces and protective functions; a simulated `RobotClear` bit cannot serve as one.

## Robot request and acknowledgement protocol

Unlike a single unconfirmed output pulse, the committed v1.1 `FB_RobotInterface` uses transaction numbers and acknowledgment stages. It checks that `AcceptedSequenceID` equals the active `SequenceID` before advancing.

```mermaid
sequenceDiagram
    participant CELL as FB_CellController
    participant IF as FB_RobotInterface
    participant ROB as FB_RobotSimulator
    CELL->>IF: StartJob + RequestedJobID (10 or 20)
    IF->>ROB: JobRequest + JobID + SequenceID
    ROB-->>IF: JobAccepted + AcceptedSequenceID
    Note over IF: Check matching transaction ID
    IF->>ROB: Drop JobRequest / allow execution
    ROB-->>IF: Busy
    ROB-->>IF: JobDone + AcceptedSequenceID
    IF->>ROB: DoneAck
    ROB-->>IF: JobDone = FALSE
    ROB-->>IF: Ready
    IF-->>CELL: Done
```

**Protocol supervision:** The SCL includes separate waits and timer-based fault paths for acceptance, Busy, execution, clearing `JobDone` and return to Ready. A sequence-ID mismatch generates robot-interface error **206** in that source version. This is a **software handshake model**, not an implementation of a safety-rated robot interface or a tested vendor-specific fieldbus protocol.

## Automatic production and counting

The controller maintains a lifetime good-part counter independently of the current production batch:

```text
PartsCompleted = CycleCounter
BatchGoodParts = CycleCounter - BatchStartGood
TargetReached = (LatchedTarget > 0) AND (BatchGoodParts >= LatchedTarget)
```

At the start of a **new accepted automatic batch**, `BatchStartGood` captures the current `CycleCounter`, while `LatchedTarget` records the operator's requested quantity. Thus a later batch starts at zero batch parts without resetting lifetime production.

`StopAfterCycle` latches a stop request but allows the current valid part to complete. When the target is reached, Stop After Cycle is requested, or automatic mode is turned off, automatic repetition ends and the cell returns to idle after the active cycle. The committed v1.1 source also retains `ResumePending` for explicitly restarted interrupted batches; recovery does **not** cause unattended automatic restart.

## Fault handling and rejected-part recovery

A test-only fault path in `FB_CNCSimulator` uses both `DB_SimControl.EnableFaultInjection` and `InjectMachiningFault` while the virtual machining state is **50**. The simulator then reports fault **106**; the cell can enter supervisor fault state **900** with error **402**.

```mermaid
flowchart TD
    A["Virtual machining active"] --> B{"Fault injection enabled<br/>at machining state 50?"}
    B -->|No| C["Normal cycle completion"]
    B -->|Yes| D["CNC fault 106 / cell error 402"]
    D --> E["Automatic sequence stops"]
    E --> F{"Injection flags cleared<br/>and operator RESET?"}
    F -->|No| E
    F -->|Yes| G["CNC scrap recovery request"]
    G --> H["Prepare accessible unload state"]
    H --> I["Robot job 20 removes rejected part"]
    I --> J{"CNC and robot confirm<br/>workpiece removed?"}
    J -->|Yes| K["RejectedCounter +1; good count unchanged"]
    K --> L["Clear error / return Ready"]
    J -->|Fault or timeout| M["Recovery error / fault state"]
```

The SCL includes distinct recovery states **960–967**, guarded transitions, and watchdogs. A rejected part is counted only after the simulated scrap-removal sequence confirms an empty machine, rather than incorrectly incrementing the good counter. The separate ordinary-reset path handles other fault or empty-machine conditions.

| Code / state | Meaning in the committed simulation design |
|---|---|
| CNC **106** | Injected machining failure |
| Cell error **402** | CNC machining failure propagated to the cell |
| Cell state **900** | Cell fault / awaiting operator intervention |
| Cell states **960–967** | Machining-fault scrap-recovery sequence |
| Robot-interface error **206** | Accepted sequence ID does not match the requested transaction |

Only fault **106**, cell error **402**, state **900** and the resulting successful recovery were confirmed in the final v1.2 screenshot tests. The other details above describe the source-backed v1.1 implementation and **should not be interpreted as separately retested v1.2 paths**.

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
- **v1.2.0:** Four-screen HMI and locally validated software simulation (not a hardware-commissioned machine).

[Changelog](CHANGELOG.md) · [v1.2 release notes](RELEASE_NOTES_v1.2.md) · [Documentation index](docs/README.md) · [Roadmap](docs/ROADMAP.md)

*Siemens trademarks identify the engineering tools used; no Siemens endorsement is implied.*
