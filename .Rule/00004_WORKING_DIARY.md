# Working Diary Rule

The `06_Logs` directory is an append-only Markdown record of work turns and task handoffs. It is not a directory for test runner output.

Logs are append-only. Create a new numbered Markdown file for each meaningful work turn; never rewrite or append to an earlier turn's entry. A turn may be short or long: record enough detail to resume immediately. Record brief decisions for small turns and full evidence for complex turns.

## Plan, Audit, Report, and Log Cycle

- Every planned task starts from a Spec and has at least one linked Plan. One Spec may have multiple Plans, each in its own numbered directory beneath the Spec's Plan group.
- An urgent intervention or blocker investigation may temporarily use Notes and Logs without a new Plan, under the exception defined in the Spec README.
- The agent executes tasks from the active Plan.
- After each task execution or review loop, the agent performs an Audit, records the result in a Report, and creates an immutable Log for that turn.
- A reasoning-only turn that does not execute or review a task still gets a Log, but does not require an Audit or Report.
- A resolved urgent one-off intervention may use a linked Note + Log without a Plan, Audit, or Report, as defined in the Spec README. If follow-up work remains, create the Spec and Plan and use the normal Audit/Report cycle.
- A normal Plan closure requires at least one linked Audit, Report, and immutable Log.
- If a task is incomplete, has findings, or needs another work loop, create another linked Audit, Report, and Log set for that loop as appropriate; one Plan may have multiple such sets.
- If the Plan remains active, the next turn continues from the latest immutable Log and active Plan.

## Long Document Splitting

- Split a long Plan, Audit, Report, Log, Spec, Note, or Wiki article before it becomes difficult to scan or resume.
- Each split file keeps the same topic family and uses the next five-digit sequence.
- Put `previous: <relative-file-link>` and `next: <relative-file-link>` in frontmatter.
- Put a forward link at the end of the current file.
- Put a backward link at the start of the next file.
- The first split file is the entrypoint; all split files remain linked bidirectionally.

Every diary entry must include:

- Date and time.
- Current task.
- Links to the active Spec and Plan when they exist; for urgent unplanned work, link the Note and state why no Plan exists yet.
- Decisions made.
- Files and evidence changed.
- Blockers.
- Validation performed.
- Next action.
- Links to Notes, Audits, Reports, and Wiki articles used or created.
- Split links when the entry continues in another file.

## Turn Handoff

Before ending a turn:

1. Update the active Plan task state, if a Plan applies.
2. Record complete evidence for completed tasks and incomplete evidence for blocked or uncertain tasks.
3. When a planned task was executed or reviewed, create its Audit, decide whether to update the Wiki, and write its Report. For a resolved urgent one-off, follow the Note + Log exception.
4. Create a new Log for this turn after other artifacts exist, linking to those artifacts; never edit an earlier Log.
5. Update `.Project/00001_STATUS.md` when status, blockers, latest artifacts, or next action changed.
6. Ensure the Audit, Report, and Log for each task loop link bidirectionally across the Plan, Spec, and relevant Notes.

The latest diary entries are the recovery mechanism for model handoff. An agent must read recent entries before deciding what to do next.
