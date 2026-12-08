# Releases and version provenance

| Milestone | Scope | Artifacts |
|---|---|---|
| [v1.0.0](https://github.com/Prathap20/siemens-s7-1500-robotic-cnc-cell/releases/tag/v1.0.0) | Initial virtual robot/CNC + cell supervisor | [v1.0 SCL baseline](../../plc/baseline_v1.0/README.md), [notes](../../RELEASE_NOTES_v1.0.md) |
| v1.1 | Auto batching, stopping and simulated fault/recovery | [v1.1 SCL file](../../plc/exported/README.md), [development notes](../../RELEASE_NOTES_v1.1_DRAFT.md), [tests](../V1_1_VALIDATION.md) |
| **v1.2.0 candidate** | Four HMI screens and local software-simulation verification | [release notes](../../RELEASE_NOTES_v1.2.md), [tests](../validation/V1_2_VALIDATION.md), [evidence](../../assets/v1.2/README.md) |

**Archive integrity:** [v1.2 archive audit](V1_2_ARCHIVE_AUDIT.md). The submitted final `.zap21` archive is held privately and was not independently restored; nine nested historical backup archives were identified. The archive is not a public release asset pending review.

**Versioning rule:** Create the v1.2.0 tag on the reviewed final `main` commit *after* merging the documentation-refresh PR. Do not create a tag on a stale feature-branch commit.
