# WinCC Unified PC Runtime — operator interface

**Implemented:** Four operator screens in WinCC Unified PC Runtime V21 Update 1 at 1920 × 1080 layout, communicating with the simulated S7-1500.

| Screen | Primary signals and operator use | Actual runtime image |
|---|---|---|
| `01_Production_Overview` | `PartsCompleted`, `RejectedParts`, `ErrorCode`; Ready/Busy/Fault; Start Cycle and Reset Fault | [Screenshot](../assets/v1.2/hmi/hmi-01-production-overview.webp) |
| `02_Automatic_Production` | AutoMode, TargetGoodParts, BatchGoodParts, TargetReached, AutoRunning; Start Production, Stop After Cycle, Clear Stop | [Screenshot](../assets/v1.2/hmi/hmi-02-automatic-production.webp) |
| `03_Robot_Monitoring` | Robot state, job ID, interface error, Ready/Busy/Accepted/Done/Safe/Fault, CNC clearance | [Screenshot](../assets/v1.2/hmi/hmi-03-robot-monitoring.webp) |
| `04_CNC_Diagnostics` | CNC state/fault, cell error, machine ready, door/chuck/part/cycle/fault, CycleComplete | [Screenshot](../assets/v1.2/hmi/hmi-04-cnc-diagnostics.webp) |

## Interaction and indication

- `Cell_Start` is a momentary command; the operator presses and releases it.
- START CYCLE background is linked to `DB_CellTest.Busy`: dark blue at idle, green during active work; both states verified by Runtime screenshots.
- `StopAfterCycle` prevents a new automatic cycle after the current one. CLEAR STOP assigns `FALSE` on a pointer click; the PLC change was observed.
- HMI numeric fields display the configured tag's **Process value**; a past issue dynamically changed their *Mode* instead, leaving the fields blank.
- CNC completion lamp and `NOT COMPLETE / COMPLETE` text are linked to `DB_CNCIO.Status.CycleComplete`, not `RobotClear`.

The simulator screens do **not** supply an industrial safety system. `RobotClear` is a test permissive, not a protective function.

[PLC signal architecture](../docs/architecture/CONTROL_AND_SIGNALS.md) · [Test report](../docs/validation/V1_2_VALIDATION.md) · [Evidence index](../assets/v1.2/README.md)
