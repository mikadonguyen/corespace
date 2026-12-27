# Spec

Contains project requirements and the Plans that deliver them.

## Spec Naming

- Every planned task must belong to a Spec. Create a Spec before creating its Plan.
- Each Spec is a single file: `NNNNN_<spec-name>.md`.
- Copy [`00000_TEMPLATE.md`](00000_TEMPLATE.md) to the next available Spec filename, beginning at `00001`; keep the template unchanged.
- One Spec may have multiple Plans.
- Store Plans in the Spec's numbered group under `03_Spec/01_Plan/NNNNN_<spec-name>/`.
- Store each Plan in its own uniquely numbered child directory: `03_Spec/01_Plan/NNNNN_<spec-name>/NNNNN_<plan-name>/`.
- Each Plan directory contains one Plan document and any supporting Plan files.
- Use the matching Spec number in the parent directory and a unique five-digit Plan number for each Plan.

## Required Spec Sections

- Objective
- Scope
- Requirements
- Constraints
- Dependencies
- Acceptance criteria
- Links to all Plans
- Research, Document, Note, Audit, Report, and Wiki links

## Bidirectional Links

Link every Plan from its Spec. Link each Plan back to its Spec. Update the Spec's Plan links when Plans are added or completed.

## Urgent and Unplanned Work

An urgent intervention or blocker investigation may begin without a new Plan when waiting to create one would delay necessary work.

- Record the immediate problem, action, evidence, and result in a Note and append-only Log.
- Link the Note and Log to the relevant existing Spec and Plan when one exists.
- If research is needed, store sourced findings in `02_Deep_Reasearch`; if the input is an authored project document, store it in `01_Document`. Cross-link the research/document, Note, Log, and affected Spec/Plan.
- If the work reveals a durable or substantial requirement, create or update a Spec and one or more Plans, then link the prior Note and Logs to them.
- Do not leave continuing planned work tracked only in Notes. Convert it to a Spec and Plan as soon as the urgent intervention is stable.
- A one-off urgent intervention can remain Note + Log only when it is resolved and does not create follow-up work. Record the reason it has no Plan in the Log.
- Research findings belong in `02_Deep_Reasearch`; authored or supplied project documentation belongs in `01_Document`. Notes capture the immediate work context and link to those source artifacts.
