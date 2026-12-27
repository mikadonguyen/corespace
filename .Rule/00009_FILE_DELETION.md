# File Deletion and Recovery Rule

Never permanently delete an ordinary project file as the first step.

## Standard Deletion Path

1. Add file cleanup as an explicit task in the active Plan, including exact paths and reason.
2. Check whether the files are referenced by active Specs, Plans, Audits, Reports, Logs, Wiki articles, code, or build/release processes.
3. Move the files, preserving their relative paths where practical, into a uniquely named directory under `12_Archived`.
4. Record original paths, archive date, reason, and relevant links in a numbered Markdown record in the archive.
5. Verify the archived files are recoverable and update inbound links.
6. When the archived files are confirmed unnecessary, move them to `13_Trash` and record the move date.
7. Keep files in Trash for at least 7 full days from the recorded move date.
8. At the start of work, inspect Trash for items whose 7-day retention has elapsed. Add cleanup as a task in the active Plan or a maintenance Plan.
9. After the retention period, permanently delete only the specifically recorded files after verifying their paths and confirming no active references remain.
10. Record the deletion date and exact paths in the Plan and a linked Log.

Never recursively delete a broad directory, use unresolved wildcards, or delete a path whose contents and scope have not been inspected.

## Build Artifact Exception

Generated old build outputs are the exception to moving the actual files through Archive and Trash, because retaining large reproducible artifacts can exhaust disk space.

- Deleting old build outputs must be an explicit task in the active Plan.
- Keep the most recent build output. Also retain any older output still required by an active release, Plan, Audit, Report, or other explicit reference.
- Before deleting an older build, record enough provenance to reproduce and trace it: original path, build date, source revision, build command/configuration, result, and any relevant artifact identifiers.
- Record this provenance and the cleanup action in the Plan and in a linked Report or Log. The record is the archived recovery information; the large generated output itself may be deleted immediately after verification.
- Verify the retained latest output and the provenance record before deleting old outputs.
- Delete only inspected, explicitly listed build outputs; never delete source, configuration, caches of unknown purpose, or release artifacts under this exception.
- Include the cleanup result and any freed-space measurement in the Audit or Report.

The latest build must not be deleted by the old-build cleanup task.
