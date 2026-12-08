# Reproducing the v1.2 virtual CNC cell — verification checklist

> This is a **proposed repeat-test procedure**, not a claim that a clean restoration was performed. The saved final `Robotic_CNC_Cell_Final.zap21` archive is not publicly distributed in this repository.

## Prerequisites

- Licensed/trial TIA Portal **V21 Update 1** with S7-1500 controller support.
- **Standard S7-PLCSIM V21**, compatible CPU 1516-3 PN/DP.
- **WinCC Unified PC Runtime V21 Update 1** configured for the local Runtime host.
- A Siemens-supported Windows environment and access to a reviewed, saved final TIA project archive.
- No physical actuators, robots, or CNC hardware are to be controlled by this procedure.

## Test sequence

1. Retrieve the **reviewed** `.zap21` archive in TIA Portal, inspect the S7-1500 and Unified PC Station, and note the device names and paths.
2. Compile PLC and HMI; save compile logs and do **not** equate the historical zero-error screenshot with a new compile pass.
3. Start the intended simulated S7-1500 instance in S7-PLCSIM V21, explicitly switch the instance ON, download the PLC and set it to RUN.
4. Open `WT_HMI_Test`; confirm `DB_CellTest.Fault = FALSE`, CNC and robot Ready TRUE and `DB_SimControl` injection bits FALSE.
5. For this virtual implementation only, set/check `DB_CNCIO.Command.RobotClear = TRUE` as the **non-safety-rated software test permissive**.
6. Start WinCC Unified PC Runtime and confirm that the four screens display live numeric and Boolean PLC tags.
7. With AutoMode FALSE, use the manual Start command. Capture Busy, counter increase by one, and return to Ready.
8. With AutoMode TRUE, set a target and test fresh batch initialization, TargetReached and stop-after-cycle. Confirm actual target/batch values in watch table.
9. In a separate controlled simulation test, enable the two `DB_SimControl` machining-fault flags, start a batch, and observe CNC fault 106 / cell error 402. **Disable injection before RESET FAULT**; document post-reset Ready and rejected-part accounting.
10. Save the validation captures and version hashes. Do not assume values are zeroed between test sessions.

## Known technical caveats

- `PartsCompleted` is cumulative and backed by internal `CycleCounter`; writing output fields in the watch table is not a reset.
- Pointer Press/Release versus Press-key events are distinct in WinCC Unified. Verify HMI command events for actual hardware/UI interactions.
- A green HMI status lamp is not an industrial safety indication.
- Do not copy older cloud-demo IP addressing into a different machine; PLC-to-Runtime tag connections depend on local simulator networking.
- The previous local IIS 500.1001 startup error was resolved during development but without a confirmed root cause.

## Release gate

Before claiming **reproducible from public source**, export v1.2 actual block/DB/UDT source from the saved project, review the engineering archive, and document a fresh clean restore, compile, download and test on a supported environment.

[Architecture](../architecture/V1_2_ARCHITECTURE.md) · [Validation matrix](../validation/V1_2_VALIDATION.md)
