# v1.2 — Four-screen WinCC Unified HMI and local simulation

**Validation date:** 2026-12-08  
**Status:** Proposed development release (simulation validated; archive restore pending)

## Changes
- Expanded the WinCC Unified runtime from two to four HMI screens: Production Overview, Automatic Production, Robot Monitoring and CNC Diagnostics.
- Fixed robot/CNC numeric process-value bindings, indicator animations and CNC Cycle Complete mapping.
- Verified manual START CYCLE button color changes with PLC Busy feedback.
- Corrected mouse interaction on START PRODUCTION and CLEAR STOP buttons.
- Tested the local engineering environment: TIA Portal V21 Update 1, S7-PLCSIM V21 and WinCC Unified PC Runtime V21 Update 1.

## Test highlights
- New target-three automatic batch: cumulative good **3 → 6**, batch **0 → 3**, target reached, cell ready.
- Stop After Cycle with target ten: cumulative good **6 → 7**, batch **1/10**, stopped below target.
- Injected CNC machining fault **106** propagated to cell error **402**, cell state **900**.
- Operator Reset Fault cleared faults/codes and restored Ready; good parts held at **7**, reject count increased to **1**.
- Manual single cycle advanced good parts **7 → 8**, START CYCLE button dark blue → green → dark blue, final cell ready without fault.

See [v1.2 validation](docs/V1_2_VALIDATION.md), [architecture](docs/V1_2_ARCHITECTURE.md) and [evidence/release checks](docs/V1_2_EVIDENCE_AND_RELEASE.md).

## Limits
Robot and CNC are simulated PLC FBs, not physical hardware. No industrial safety acceptance, plant commissioning or formal FAT/SAT is claimed. The supplied final `.zap21` engineering archive was inspected for basic metadata but has not been independently restored or compiled. Public screenshot binaries and the archive are not committed in this draft PR.
