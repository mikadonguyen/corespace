# Build

Contains build documentation, release configuration, and packaged artifacts.

- Filename format: `NNNNN_<build-topic>.md`.
- Link build evidence to Specs, Plans, Audits, Reports, and Logs.
- Track build dates, source revisions, output paths, and approximate sizes.
- Retain the most recent build and any older outputs required by active work or releases.
- Record provenance for old outputs in the active Plan and a linked Report or Log before removing them; see [`.Rule/00010_BUILD_CLEANUP.md`](../.Rule/00010_BUILD_CLEANUP.md).
- Do not commit unnecessary binaries, artifacts, or secrets.
