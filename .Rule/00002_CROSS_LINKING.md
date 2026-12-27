# Cross-Linking Rule

## Required Metadata

Every numbered project artifact (Spec, Plan, Document, Research, Note, Audit, Report, Log, Wiki article, or project technical document) should include this frontmatter. Structural `00000_README.md` files, templates, and rule files are instructions rather than work artifacts and are exempt. Use the appropriate `type` for artifacts, empty lists when there are no related artifacts, and repository-relative paths for links.

```yaml
---
id: NNNNN_<name>
type: document|research|spec|plan|audit|report|log|note|wiki
status: draft|active|blocked|done|archived
previous: null
next: null
links:
  documents: []
  research: []
  specs: []
  plans: []
  notes: []
  logs: []
  audits: []
  reports: []
  wiki: []
  code: []
---
```

Use the exact keys and list types shown above in every work artifact. Each link is a repository-relative path. `id` must match the filename's five-digit prefix and topic. Do not add duplicate scalar `spec` or `plan` fields; use `links.specs` and `links.plans`, which support many-to-many relationships. Scope IDs by their repository-relative path; a sequence may restart in a different project or Plan directory.

## Status Values

- `draft`: created but not ready for active use.
- `active`: current work or valid reference.
- `blocked`: cannot proceed; state the blocker and evidence.
- `done`: completed and reviewed; retain as history.
- `archived`: inactive and moved to the archive.

## Bidirectional Linking

When a relationship exists, add links in both artifacts:

- Spec links to every related Plan and related Research.
- Plan links back to its Spec and to implementation evidence.
- Log entry links to active Spec, Plan, Notes, Audits, Reports, or Wiki articles.
- Audit links to tested evidence and its Report.
- Report links to the source Audit, Plan, and Log entries.
- Notes link to the Spec or Plan that they clarify.
- Wiki articles link to active source artifacts and are updated when sources change.
- Urgent Note and Log artifacts link to each other and to any related Spec, Plan, Research, Document, Audit, or Report.
- Use reciprocal links whenever both artifacts are under workspace control.

## Split Artifact Continuation

- Start: `previous: null`, `next: <relative-link>`.
- Middle: both `previous` and `next` point to relative file links.
- End: `next: null`, `previous: <relative-link>`.
- Add `Previous` and `Next` links in the Markdown body.
- Never split within the same sentence, table row, code block, or definition.

## Conflict Precedence

When evidence conflicts, use this precedence:

1. Explicit user requirements.
2. Active Spec.
3. Active Plan.
4. Current Status.
5. Recent Logs.
6. Audit and executable evidence.
7. Reports and Wiki summaries.

If two artifacts have equal precedence and conflict, mark the issue blocked, record both sources in a Note, and do not overwrite evidence.
