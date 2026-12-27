# Traceability Example

```text
03_Spec/00001_EXAMPLE.md
03_Spec/01_Plan/00001_EXAMPLE/
  00001_FIRST_PLAN/
    00001_PLAN.md
  00002_SECOND_PLAN/
    00001_PLAN.md
04_Audit/00001_EXAMPLE.md
05_Report/00001_EXAMPLE.md
06_Logs/00001_2026-12-27_EXAMPLE.md
09_Notes/00001_EXAMPLE.md
11_Wiki/00001_EXAMPLE.md
```

Required links:

- Spec -> all related Plans, Research, Notes, Logs.
- Plan -> Spec, implementation evidence, Notes, Logs.
- Audit -> Plan, Spec, evidence, Report.
- Report -> Plan, Spec, Audit, Logs.
- Log -> Plan, Spec, changes, Audit, Report, Notes.
- Wiki -> source artifacts; active source artifacts also link back to Wiki.

When a turn does not finish the Plan:

```text
Plan remains active
→ create immutable Log 00001
→ Task continues
→ Audit 00001
→ Report 00001
→ create immutable Log 00002
→ Audit 00002
→ Report 00002
→ create final immutable Log
→ Plan done
```

An urgent intervention may temporarily use Note + immutable Log without a new Plan. If follow-up work remains, create or update the Spec and Plan, then link the earlier Note and Logs.
