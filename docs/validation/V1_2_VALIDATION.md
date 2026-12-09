# v1.2 — Software simulation validation report

**Date:** 2026-12-08  
**System:** Robotic CNC Machine Tending Cell — S7-1500 (CPU 1516-3 PN/DP)  
**Environment:** TIA Portal V21 Update 1; S7-PLCSIM V21 (standard, local); WinCC Unified Engineering and PC Runtime V21 Update 1; local Windows workstation (operating-system compatibility has not been independently verified).  
**Evidence:** operator-provided Runtime and PLC watch-table screenshots in the accompanying evidence package; 21 original curated screenshots and an evidence checksum manifest are now committed under `assets/v1.2/`.

> **Scope:** Functional software-in-the-loop simulation with robot/CNC simulated by PLC function blocks. This is **not** a FAT, SAT, commissioning record, certified safety test, or a demonstration with physical robot/CNC hardware.

## Traceability matrix

| ID | Scenario | Precondition / stimulus | Observed outcome | Evidence status |
|---|---|---|---|---|
| V12-01 | PLC/HMI compile and communication | PLC compiled and downloaded; HMI rebuilt; runtime started | HMI compiled with 0 errors and 0 warnings; PLC RUN; all four HMI screens rendered; read/write tags exercised | [Compile screenshot](../../assets/v1.2/validation/compile-0-errors-0-warnings.webp); [four HMI screens](../../assets/v1.2/README.md) |
| V12-02 | HMI operator writes | Auto Mode ON, target set to 3 | DB_CellTest.AutoMode became TRUE; TargetGoodParts became 3 | [Batch-start watch table](../../assets/v1.2/validation/batch-start-plc-watch-table.png) |
| V12-03 | Fresh automatic batch | Prior cumulative count 3, target 3; START PRODUCTION | BatchGoodParts reset to 0 on initialization; AutoRunning TRUE; completion: PartsCompleted 6, BatchGoodParts 3, TargetReached TRUE, AutoRunning FALSE, Ready TRUE, Fault FALSE | [Target complete](../../assets/v1.2/validation/batch-target-complete.png) |
| V12-04 | Stop After Cycle | Cumulative count 6, target 10; stop requested mid-production | Cumulative count 7; batch count 1/10; AutoRunning FALSE, Ready TRUE, Busy FALSE, TargetReached FALSE; StopAfterCycle TRUE until cleared | [Stop-after-cycle watch table](../../assets/v1.2/validation/stop-after-cycle-result.png); no measured timing |
| V12-05 | CLEAR STOP interaction | StopAfterCycle TRUE; operator pressed CLEAR STOP | StopAfterCycle became FALSE. Operator reported immediate response after moving SetTagValue to mouse-click event | [Clear Stop screenshot](../../assets/v1.2/validation/clear-stop-idle-result.png); latency not measured |
| V12-06 | CNC machining fault injection | DB_SimControl.EnableFaultInjection and InjectMachiningFault TRUE, machining state 50 | CNC fault 106; cell error 402; Cell StateOut 900; CNC and cell Fault TRUE; automatic production stopped; cumulative good count remained 7 | [Fault watch table](../../assets/v1.2/validation/fault-injection-plc.png) and [CNC diagnostics](../../assets/v1.2/validation/fault-cnc-diagnostics.webp) |
| V12-07 | Reset and recovery | Injection bits FALSE; operator RESET FAULT | Cell and CNC Fault FALSE; codes 0; StateOut 0; Ready TRUE; good parts remained 7; RejectedParts became 1 | [Recovery watch table](../../assets/v1.2/validation/fault-reset-recovery-watch-table.png) |
| V12-08 | Manual cycle / button feedback | AutoMode FALSE, Ready TRUE, no fault; START CYCLE once | START CYCLE dark blue while idle, green during Busy, dark blue after completion; PartsCompleted 7→8, RejectedParts remained 1; final Ready TRUE, Fault FALSE, ErrorCode 0 | [Running](../../assets/v1.2/validation/manual-cycle-running-start-green.webp), [completed](../../assets/v1.2/validation/manual-cycle-finished-overview.webp), [PLC](../../assets/v1.2/validation/manual-cycle-final-watch-table.webp) |
| V12-09 | Diagnostic displays | Link six numeric I/O fields and correct cycle-completion tag/text list | Robot State, Job ID, Robot Interface Error, CNC State, CNC Fault Code, Cell Error Code display values; CNC completion lamp linked to CNC CycleComplete rather than RobotClear | [Process tag](../../assets/v1.2/validation/cycle-completion-display-tag.png) and [text list](../../assets/v1.2/validation/symbolic-cycle-complete-text-list.webp) |

## Important implementation notes

- **Cumulative vs batch counts:** `PartsCompleted` reflects controller internal `CycleCounter`. `BatchGoodParts = CycleCounter - BatchStartGood`. Directly modifying displayed output tags in the watch table is not a valid counter reset; a fresh batch captures a new baseline.
- **Start / stop HMI events:** `Press key` (keyboard) and pointer `Press`/`Release` or `Click left mouse button` are distinct events. Mouse-event corrections were necessary during testing; record the exact events from the authoritative exported project.
- **Fault code chain:** Machining simulator fault 106 was observed propagating to cell error 402. In the recovered state both returned to zero.
- **RobotClear:** Simulation permissive; not safety-rated. No hardware safety interlocks were validated.
- **Timing:** No instrumented latency, deterministic cycle-time or trace capture is available. Do not infer timing performance from screenshots.
- **IIS:** An earlier local WinCC Unified IIS 500.1001 startup failure disappeared; its root cause was **not conclusively established**.

## Final observed state

`PartsCompleted = 8`, `RejectedParts = 1`, `Ready = TRUE`, `Busy = FALSE`, `Fault = FALSE`, `ErrorCode = 0`, `StateOut = 0`.

## Release gates still open

- Confirm screenshots render after any GitHub Markdown or path changes.
- Add the saved authoritative v1.2 `.zap21` project archive only after checking size, license, privacy, and project portability. It is not in this PR.
- Export actual current v1.2 SCL/DB/UDT source; preexisting baseline exports must not be relabeled as v1.2.
- Run a clean archive restore, compile, and download on a supported Siemens Windows environment.
- Test safety interfaces and physical robot/CNC hardware separately before claiming industrial deployment readiness.
