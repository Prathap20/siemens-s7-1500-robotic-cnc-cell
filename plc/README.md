# PLC source, snapshots, and provenance

The repository includes **different historical kinds of source**. Do not mix them or claim the older exports correspond exactly to the current v1.2 project.

| Folder | What is present | What it does *not* prove |
|---|---|---|
| [`baseline_v1.0/`](baseline_v1.0/README.md) | Original combined v1.0 SCL export (5 FBs, 12 DBs, 4 UDTs), historical baseline | Current v1.2 HMI/PLC state |
| [`exported/`](exported/README.md) | Existing combined `PLC_CNC_Cell_v1.1_Complete_Source_Export.scl` | Independently verified equality to final v1.2 download |
| [`v1.1_reference/`](v1.1_reference/README.md) | Prepared development bodies, diff and fault-demo declaration | An independently restored complete project |
| [`reference_snapshots/`](reference_snapshots/README.md) | Historical code snapshots | Production deployment readiness |

## Main functional blocks

- `FB_CellController`: cell sequence, batch/target handling, fault response and part counters
- `FB_RobotInterface` and `FB_RobotSimulator`: robot handshake and virtual jobs
- `FB_CNCController` and `FB_CNCSimulator`: CNC requests, virtual machining, injection and recovery
- `DB_CellTest`, `DB_RobotIO`, `DB_CNCIO`, `DB_SimControl`: simulated I/O, control and test signals

The graphical Main OB1 and other engineering objects require the TIA project archive. The operator supplied a final `.zap21` archive whose ZIP integrity and version metadata were checked; **no independent TIA restore/recompile has been performed**.

For a reproducible v1.2 source release, export final FBs/DBs/UDTs and OB/FC logic **from the saved, tested project**, store in a separate version-labeled directory, and record a verification hash. Do not rename `v1.1` artifacts as `v1.2`.

[Architecture](../docs/architecture/V1_2_ARCHITECTURE.md) · [Source-audit history](../docs/SOURCE_EXPORT_AUDIT.md) · [TIA archive policy](../tia-archive/README.md)
