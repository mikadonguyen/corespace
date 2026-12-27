# Build Cleanup and Disk-Space Rule

The `07_Build` directory may contain large, reproducible outputs. Track their age, size, source revision, and references so obsolete builds can be removed before disk usage prevents work.

## At the Start of Work and Before a Build

1. Read `.Project/00002_MANIFEST.md` and the relevant build documentation.
2. At the start of work, inspect `07_Build` for obsolete outputs and record cleanup work in the active Plan when needed.
3. Before building, check available disk space and inspect the existing build outputs.
4. Identify the most recent build and any outputs referenced by active work or releases.
5. If cleanup is needed, add it as an explicit task to the active Plan before deleting anything.

## Build Record

For each build, record in the Plan, Report, or Log:

- Build date and status.
- Source revision or commit.
- Build command and relevant configuration.
- Output paths and approximate sizes.
- Whether the output is the latest build or is referenced by a release or active artifact.

## Cleanup

- Retain the most recent build output.
- Preserve any older outputs that are explicitly required by a release or active artifact.
- For every other old output selected for cleanup, record its provenance in the Plan and a linked Report or Log before deletion, following `.Rule/00009_FILE_DELETION.md`.
- Verify the latest output and records first; then delete only the exact old output paths named in the Plan.
- Report the paths removed and the disk space reclaimed.
- If available space is critically low, prioritize safe cleanup of known reproducible old build outputs; do not broaden the deletion scope.

Build artifacts are not working diaries. Record the work narrative in `06_Logs` and the outcome/evidence in `05_Report`.
