# v1.2 test evidence gallery

Images are original screenshots from the simulated PLC/HMI session. The [full matrix](V1_2_VALIDATION.md) records the preconditions and observed values; the [checksum manifest](../../assets/v1.2/EVIDENCE_MANIFEST.csv) preserves file provenance.

## Production batching

| Run and target | PLC verification |
|---|---|
| ![Automatic production during run](../../assets/v1.2/validation/batch-running-hmi.webp) | ![Target reached watch table](../../assets/v1.2/validation/batch-target-complete.png) |

**Observed:** An automatic batch of three good parts reached target, with cumulative good parts 3 → 6 and the cell returning to Ready.

## Controlled stop

![Stop after cycle](../../assets/v1.2/validation/stop-after-cycle-result.png)

**Observed:** Stop After Cycle left the batch at 1/10 and cumulative count at 7; no measured cycle-time claim is made.

## Machining fault 106 → cell fault 402

| CNC fault | Cell status |
|---|---|
| ![Injected CNC fault 106](../../assets/v1.2/validation/fault-cnc-diagnostics.webp) | ![Cell error 402](../../assets/v1.2/validation/fault-cell-overview.webp) |

## Fault reset and recovery

![Fault recovery PLC watch table](../../assets/v1.2/validation/fault-reset-recovery-watch-table.png)

**Observed:** Fault FALSE, Ready TRUE, error cleared, cumulative good count held at seven, rejected count one.

## Manual cycle and button state

| In progress | After completion |
|---|---|
| ![Green Start during Busy](../../assets/v1.2/validation/manual-cycle-running-start-green.webp) | ![Idle after good part eight](../../assets/v1.2/validation/manual-cycle-finished-overview.webp) |

**Observed:** The Start Cycle button changed blue → green → blue. Final cumulative good parts = eight, rejected = one, Fault FALSE and Ready TRUE.

## Verification limits

Visual evidence cannot establish safety integrity, exact sequencing latency, an independent archive restore, or physical CNC/robot motion. The `DB_CNCIO.Command.RobotClear` flag remains simulation-only.
