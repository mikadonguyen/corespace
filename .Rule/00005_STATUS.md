# Status and Handoff Rule

`.Project/00001_STATUS.md` is the short recovery snapshot. Logs remain the detailed turn history.

Logs are immutable turn records: create a new file for each meaningful turn. Update Status to point to the newest Log; never edit an earlier Log to represent a later turn. When work is temporarily handled as Note + Log without a Plan, Status must point to those artifacts and say whether follow-up Spec/Plan creation is required.

## Required Status Fields

- Current State
- Active Spec
- Active Plan
- Active Tasks
- Completed Tasks
- Blocked Tasks
- Latest Log
- Latest Audit
- Latest Report
- Next Action
- Evidence
- Hardware Baseline
- Current Resource Snapshot

At project initialization, collect the hardware baseline and current resource snapshot according to `.Rule/00011_HARDWARE_STATUS.md`. Refresh the current snapshot at the start of work; preserve baseline history when hardware changes.

## Git State

When the project has a Git repository, record:

- Branch
- Commit
- Dirty files
- Uncommitted changes

Do not assume Git state; inspect it or mark it unknown.
