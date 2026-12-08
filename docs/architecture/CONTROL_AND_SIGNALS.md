# Control and signal ownership (v1.2)

## Blocks and boundaries

| Component | Responsibility |
|---|---|
| `FB_CellController` | Supervisory sequencing, manual/automatic modes, good/rejected counters, fault states |
| `FB_RobotInterface` | Robot command/status handshake, sequence ID and completion supervision |
| `FB_RobotSimulator` | Simulated robot job accept/busy/done/safe signals |
| `FB_CNCController` | CNC load/unload and machining supervision, fault and scrap recovery |
| `FB_CNCSimulator` | Simulated CNC door/chuck/machining behavior and code-106 injection |

## Observed PLC tags

| Signal | Usage |
|---|---|
| `DB_CellTest.Start` | Momentary start command from HMI |
| `DB_CellTest.Reset` | Operator reset request |
| `DB_CellTest.Ready / Busy / Fault / ErrorCode / StateOut` | Cell status and state |
| `DB_CellTest.PartsCompleted / RejectedParts` | Cumulative good/rejected counters |
| `DB_CellTest.AutoMode / AutoRunning` | Auto mode and active auto sequence |
| `DB_CellTest.TargetGoodParts / BatchGoodParts / TargetReached` | Target and accepted batch progress |
| `DB_CellTest.StopAfterCycle` | Stop-after-current-part request |
| `DB_CNCIO.Status.MachineReady / Fault / CycleComplete` | CNC readiness, fault and completion |
| `DB_CNCIO.Command.RobotClear` | Manual **simulation** clearance permissive |
| `DB_SimControl.EnableFaultInjection / InjectMachiningFault` | Test-only deterministic CNC fault |

## Recorded state behavior

The inspected control logic assigns `PartsCompleted := CycleCounter` and `BatchGoodParts := CycleCounter - BatchStartGood`. A new accepted batch records the baseline; test watch-table writes to output tags do not reset the internal counters.

During CNC fault injection, `DB_CellTest.StateOut = 900`, `ErrorCode = 402`, CNC fault code = **106**. After operator reset, Ready TRUE, Fault FALSE, and codes zero were observed. These numbers represent observed software behavior, not an external standardized error-code taxonomy.

## Engineering limitation

No physical motion permit wiring, protective guarding, safe stopping, robot-zone monitoring or independently tested interlocking. The `RobotClear` simulation bit is **not** a safety-rated permissive.

[Functional tests](../validation/V1_2_VALIDATION.md) · [HMI](../../hmi/README.md)
