# Development roadmap

## v1.0.0 — Published baseline (November 2026)
- Simulated robot/CNC state machines, controller handshake, single-cycle cell supervisor and basic Unified monitoring.

## v1.1 — Historical development milestone (November 2026)
- Automatic batching and configurable target, Stop After Cycle, deterministic machining fault 106 and scrap recovery.
- Two-screen WinCC Unified HMI and documented test evidence. Combined v1.1 SCL export present but the final tested v1.2 source equivalence has not been checked.

## v1.2.0 — Software simulation milestone (8 December 2026)
- Four-screen WinCC Unified interface including robot status and CNC diagnostics.
- Local standard S7-PLCSIM V21 / WinCC Unified PC Runtime V21 Update 1.
- Manual Start Busy visual feedback, automatic target runs, controlled stop, machining fault 106 → cell 402 and operator reset/recovery verified.
- Twenty-one curated test screenshots and checksum manifest committed.
- **Open provenance gates:** final v1.2 source export, independent archive restore/compile, archive distribution review.

## v1.3 — Proposed engineering-hardening work
- PLC-acknowledged HMI requests, communication-quality handling and meaningful denied-command feedback.
- Improved simulation inventory, fault attempt accounting, logs, alarm history and automated tests.
- Automated robot-clear model for simulation, with explicit isolation from any safety-rated permits.
- Full source export and clean restore/rebuild verification.

## Future physical integration (outside current scope)
- Hardware PLC/robot/CNC I/O design, safe machine interfacing, protective functions, hazard assessment, FAT/SAT and independent safety validation.
