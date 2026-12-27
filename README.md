# corespace

> Skill yourself, not your agent.

## Project Purpose

This workspace allows any agent to continue work immediately, without dependence on a specific model or harness.

All project context is stored in readable Markdown files with numbered structure, clear evidence, and traceable handoff records.

## Required Start Sequence

1. Read this file.
2. Read [`.Rule/00001_REASONING.md`](.Rule/00001_REASONING.md).
3. Read applicable files in [`.Rule`](.Rule/).
4. Read [`.Rule/00012_WORKFLOW.md`](.Rule/00012_WORKFLOW.md).
5. Read [`.Project/00001_STATUS.md`](.Project/00001_STATUS.md).
6. Read [`.Project/00002_MANIFEST.md`](.Project/00002_MANIFEST.md).
7. Read recent files in [`06_Logs`](06_Logs/00000_README.md) to recover current context.
8. Read the relevant Spec and Plan before planned implementation. For urgent work that cannot wait, follow the Note + Log exception in `03_Spec/00000_README.md`.

## Directory Structure

- [`01_Document`](01_Document/00000_README.md): general documentation.
- [`02_Deep_Reasearch`](02_Deep_Reasearch/00000_README.md): in-depth research.
- [`03_Spec`](03_Spec/00000_README.md): specifications and implementation plans.
- [`04_Audit`](04_Audit/00000_README.md): audits and findings.
- [`05_Report`](05_Report/00000_README.md): summary reports.
- [`06_Logs`](06_Logs/00000_README.md): append-only working diaries.
- [`07_Build`](07_Build/00000_README.md): builds, releases, and artifacts.
- [`08_Tools`](08_Tools/00000_README.md): support tools.
- [`09_Notes`](09_Notes/00000_README.md): quick and intermediary notes.
- [`10_Codebase`](10_Codebase/00000_README.md): source code and source documentation.
- [`11_Wiki`](11_Wiki/00000_README.md): long-term reference documentation.
- [`12_Archived`](12_Archived/00000_README.md): inactive resources.
- [`13_Trash`](13_Trash/00000_README.md): content pending deletion.
- [`.Rule`](.Rule/00000_README.md): portable workspace rules.
- [`.Project`](.Project/00000_README.md): project state and environment manifest.
- [`.Agent`](.Agent/00000_README.md): agent definitions.
- [`.Skill`](.Skill/00000_README.md): reusable skills.

## General Rules

- Every regular workspace directory begins with a sequence prefix; `.Rule`, `.Project`, `.Agent`, and `.Skill` are fixed exceptions.
- Every Markdown file except the root `README.md` begins with a sequence prefix.
- Every planned task has a Spec and a linked Plan; one Spec may have multiple Plans. The urgent-work exception uses linked Notes and Logs until stable.
- Every meaningful work turn gets its own immutable, dated Markdown Log entry.
- Specs, Plans, Logs, Notes, Audits, Reports, and Wiki articles cross-link bidirectionally when relevant.
- Tool logs and test runner output are not working diaries.