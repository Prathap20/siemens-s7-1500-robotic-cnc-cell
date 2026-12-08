# v1.2 architecture — Four-screen WinCC Unified CNC cell

**Scope:** Software-only PLC simulation of a robot tending a virtual CNC machine. There is no physical robot/CNC and no safety-certified interlocking.

## Software stack

- TIA Portal V21 Update 1 / STEP 7 Professional V21
- S7-1500 CPU 1516-3 PN/DP, simulated in standard S7-PLCSIM V21
- WinCC Unified PC Runtime V21 Update 1 (local machine)
- Robot interface and virtual robot: `FB_RobotInterface`, `FB_RobotSimulator`
- CNC interface and virtual CNC: `FB_CNCController`, `FB_CNCSimulator`
- Supervisory control: `FB_CellController`

```mermaid
flowchart TD
  HMI["WinCC Unified PC RT (4 screens)"] <--> PLC["FB_CellController (S7-1500)"]
  PLC <--> RI["FB_RobotInterface"]
  RI <--> RS["FB_RobotSimulator"]
  PLC <--> CC["FB_CNCController"]
  CC <--> CS["FB_CNCSimulator"]
  SIM["DB_SimControl"] --> CS
```

## HMI screen inventory

| Screen | Function |
|---|---|
| `01_Production_Overview` | Good/rejected counters, cell state, manual start and fault reset |
| `02_Automatic_Production` | Mode, target, batch count, automatic start, Stop After Cycle, Clear Stop |
| `03_Robot_Monitoring` | Robot status lamps, numeric state, active job ID, error |
| `04_CNC_Diagnostics` | Machine status, numeric CNC state/errors, cycle-complete lamp and text |

All four screens use a 1920 × 1080 layout; status-card backgrounds remain static, while individual lamps are PLC-driven.

## Verified signals and presentation

- `Cell_Start` → `DB_CellTest.Start`: manual start command, with the original momentary behavior preserved.
- `Cell_Busy` → `DB_CellTest.Busy`: Start Cycle button green while Busy TRUE, blue otherwise.
- `Auto_Mode` → `DB_CellTest.AutoMode`: operator mode command.
- `Stop_After_Cycle` → `DB_CellTest.StopAfterCycle`: stop request; Clear Stop sets FALSE.
- `Rob_Ready` → `DB_RobotIO.Status.Ready`.
- `Rob_Clear` → `DB_CNCIO.Command.RobotClear`: **simulation permissive only**.
- `Cnc_Cycle_Complete` → `DB_CNCIO.Status.CycleComplete`: lamp and symbolic text NOT COMPLETE (0) / COMPLETE (1).

An alternative HMI alias `Cnc_CycleComplete` was seen pointing at the same PLC signal. Duplicate cleanup was deferred pending full reference review.

## Counter ownership

`PartsCompleted := CycleCounter`; `BatchGoodParts := CycleCounter - BatchStartGood`. A new accepted batch records the cumulative baseline. Direct watch-table modification of output counters does not reset internal state.

## Limitations

This is software-in-the-loop simulation only. RobotClear is not safety-rated. Hardware commissioning, safe I/O interlocks, E-stops, FAT/SAT and functional safety validation are **not demonstrated**. See [v1.2 validation](../validation/V1_2_VALIDATION.md).
