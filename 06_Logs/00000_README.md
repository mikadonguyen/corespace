# Logs

Contains append-only Markdown working diaries.

- This directory records what the agent or human is doing and has done.
- Filename format: `NNNNN_YYYY-MM-DD_<topic>.md`.
- Copy [`00000_TEMPLATE.md`](00000_TEMPLATE.md) to the next available Log filename, beginning at `00001`; keep the template unchanged.
- Create a new immutable diary entry for each meaningful reasoning or execution turn; never edit an earlier turn's entry.
- Short turns may use short Logs; complex turns require decisions, evidence, blockers, and next action.
- Read recent entries first when starting or handing off work.
- Link every entry to the active Spec, Plan, Notes, Audits, Reports, and Wiki articles.
- Do not store test runner output or raw tool logs here.
- Do not store secrets or credentials.
