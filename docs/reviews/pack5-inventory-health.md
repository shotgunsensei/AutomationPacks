# Reviewed read-only inventory edition

Review reference: `SNAP-20261227-INV-01`

- Named reviewer: John T. Williams Jr., owner, Shotgun Ninjas Productions.
- Human review decision recorded December 27, 2026 at 19:05 Eastern (UTC December 28, 2026 at 00:05, minute precision).
- Approved scope: the exact hardened inventory edition at `packs/reviewed/read-only/pack5_inventory_health.ps1` for first-party Apache-2.0 redistribution; risk tier low, read-only intent. This approval does not cover the original inventory packs or any other scripts.
- Exact reviewed source: Git blob SHA-1 `678d3012ec862b5845e2a0e8599b5d6e4ae1f91e`; raw SHA-256 `0469cc20a14f2390b8ab550905067517ad2c48d38c7dfbdb61e8d8e2846033c0`; catalog-normalized (LF, trimEnd) SHA-256 `74886f8880804b17113a4098efd62e9f475796b6f78f4f635fc2687d30c8cf5d`.
- Original source: this repository's `main` commit `ca0e55fd086f6751a43964927166bfa69db012b6`, `packs/powershell/pack5_inventory_health.ps1` blob `9593fe4283dea6899605daa4b9afb16283624626`. This is a modified, separately reviewed edition, not a replacement of the original. Repository LICENSE is Apache-2.0, exact blob `261eeb9e9f8b2b4b0d119366dda99c6fd7d35c64`.

The reviewed edition uses two local CIM reads and returns a bounded JSON projection: Windows version/build, available physical memory percentage and aggregate fixed-volume free-space counts. It does not collect raw user/device/volume identifiers or event records, access a network endpoint, write data to a fixed file, change a setting or launch another process. Missing measurements are explicit. This is not a security audit, SMART report, or complete inventory.

The pre-publication candidate was checked with a digest-locked AST and synthetic local CIM mocks, and zero findings from the OperatorOS static analyzer. No actual endpoint measurement or script execution was performed during source publication. Use only with authorized local scope; physical environment acceptance remains separate. This review is not permission to run scripts automatically, to activate any customer catalog, or to bypass native tenant adoption.
