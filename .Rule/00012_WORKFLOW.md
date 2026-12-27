# Workflow

## Session Lifecycle

1. Apply the Evidence-Only Reasoning rule.
2. Read the entrypoint documents.
3. Read recent Logs before making decisions.
4. When initializing a project environment, capture the hardware baseline and resource snapshot; at project start, refresh the current snapshot as defined in `.Rule/00011_HARDWARE_STATUS.md`.
5. Check `13_Trash` for items whose 7-day retention has elapsed, and `07_Build` for obsolete outputs. Record any cleanup in the active or maintenance Plan.
6. Identify the request type:
   - Planned or continuing work: create or identify a Spec, then create or identify a linked Plan before implementation. One Spec may have multiple Plans.
   - Urgent intervention or blocker investigation: use a Note and a new Log immediately when creating a Plan first would delay resolution. Link all research and evidence. Once stable, create/update the Spec and Plan if follow-up work remains.
7. Record clarification needs and interim findings in Notes.
8. Implement the smallest complete change.
9. Validate behavior and record evidence.
10. For a planned task execution/review loop, create its Audit, decide whether to update the Wiki, and write its Report. A resolved urgent one-off intervention may use only a linked Note and Log under the exception in `03_Spec/00000_README.md`.
11. Create a new immutable Log for the turn, linking all artifacts created in the loop.
12. Update Status and cross-links.

## Turn Loop

After any meaningful reasoning or execution turn:

1. Update the active Plan task status when a Plan applies.
2. Record new evidence or blockers and update related Notes.
3. If this turn executed or reviewed a planned task, create a linked Audit, decide whether to update the Wiki, and write a Report for that work loop. For urgent unplanned work, use Note + Log until stable; create Audit/Report if the work becomes planned or the evidence warrants formal review.
4. Create a new append-only Log file for the turn; link all relevant artifacts created or referenced. Do not modify prior turn entries.
5. Update Status and cross-links.

A reasoning-only turn requires a Log but not an Audit or Report. A resolved urgent one-off may use Note + Log only.

The turn Log may be short. It must be complete enough for another agent to continue without repeating assumptions.

## Task Completion Loop

1. Continue task execution from the active Plan.
2. Confirm the Plan is linked to its Spec. Create or update a Spec if requirements change.
3. Execute the task.
4. Audit implementation and evidence for this task loop.
5. Create or update Wiki articles for verified reusable lessons; record `Wiki: not needed` when none qualify.
6. Write the Report with Audit results, Wiki links or the reason no article was needed, and remaining work.
7. Create a new immutable Log entry for the turn.
8. Review Wiki candidates before closing the Plan.
9. Close the Plan only when at least one Audit, Report, and Log are linked.

For each task execution/review loop, create a linked Audit, Report, and immutable Log before handing off. One Plan may therefore have `N` tasks and `N` linked Audit/Report/Log sets across turns. Reasoning-only turns need a Log but do not need an Audit or Report. All artifacts must link bidirectionally.

Build cleanup is also a Plan task. Keep the most recent build, record older build provenance in a linked Report or Log, and remove only the obsolete build outputs listed in the Plan under `.Rule/00009_FILE_DELETION.md` and `.Rule/00010_BUILD_CLEANUP.md`.

## Creating Project Code

Each project lives in its own numbered directory directly under `10_Codebase`, for example `10_Codebase/01_Project_Name/`. Keep project-specific source, tests, modules, scripts, and configuration inside that project directory. Use top-level Codebase categories only for resources deliberately shared across projects.

## Agent and Skill Directories

Read `.Agent/00000_README.md` and `.Skill/00000_README.md` when using their contents. If no agent definition or skill applies, use this generic workflow; do not assume missing harness- or model-specific instructions.

## Traceability Chain

```text
Document -> Deep_Reasearch -> Spec -> Plan -> Implementation -> Audit -> Wiki decision -> Report
                                  \-> Notes -> Logs -> Status
```

## Completion Criteria

A task is complete only when implementation, required validation, evidence, and traceability links are updated.
