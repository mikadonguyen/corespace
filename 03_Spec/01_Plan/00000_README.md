# Plan

Contains implementation Plans grouped by their parent Spec.

- Each Spec has a directory named with its five-digit Spec number and topic: `NNNNN_<spec-name>/`.
- A Spec may have any number of Plans. Create one uniquely numbered child directory per Plan: `NNNNN_<plan-name>/`.
- Each Plan directory contains one primary Plan file named `00001_PLAN.md`; additional numbered Markdown files may hold split content or evidence.
- Copy [`00000_TEMPLATE.md`](00000_TEMPLATE.md) into the Plan directory as `00001_PLAN.md`; keep the template unchanged.
- The Plan directory name carries the unique Plan number within its Spec group. The primary file uses local sequence `00001`; its metadata ID matches that filename and is scoped by its path.
- Link the primary Plan file to its parent Spec and list it from that Spec.
- Record tasks, dependencies, validation, evidence, status, and next action.
- Planned work must not be tracked only in Notes or Logs; use the urgent-work exception in the Spec README only when immediate action is necessary.

Example:

```text
03_Spec/
  00001_ACCOUNT_MANAGEMENT.md
  01_Plan/
    00001_ACCOUNT_MANAGEMENT/
      00001_INITIAL_IMPLEMENTATION/
        00001_PLAN.md
      00002_ACCOUNT_RECOVERY/
        00001_PLAN.md
```
