# Siemens engineering archive — distribution and reproducibility

The project owner supplied the final `Robotic_CNC_Cell_Final.zap21` archive for v1.2. An offline ZIP integrity check passed, and the project's `ProjectInfo.txt` reported TIA Portal **V21 Update 1** and WinCC Unified **V21 Update 1**. The SHA-256 digest and structural details are documented in the [archive audit](../docs/releases/V1_2_ARCHIVE_AUDIT.md).

**Important distinctions**

- A valid ZIP checksum or archive structure is **not** proof that TIA Portal can restore or compile the complete project.
- The archive contains **nine nested historical `Backup/*.zap21` archives**, which require careful privacy/credential and distribution review before public posting.
- The `.zap21` is intentionally ignored by Git and **not committed** to the public repository.
- Older v1.0/v1.1 archives and external sources are historical, not substitutions for the tested v1.2 archive.

If publishing a binary, first re-archive a carefully reviewed copy from Siemens TIA Portal, perform a clean restore and compile, and upload the verified artifact separately as a GitHub Release asset with checksum, exact tool versions and limitations.

[Reproduction checklist](../docs/setup/REPRODUCE_V1_2.md) · [PLC source provenance](../plc/README.md)
