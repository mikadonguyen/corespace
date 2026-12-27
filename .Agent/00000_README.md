# .Agent

Contains model-neutral agent definitions used by the workspace.

- Every agent definition starts with a five-digit sequence prefix.
- Describe role, inputs, outputs, permitted directories, and stop conditions.
- Do not assume a model-specific API or harness feature.
- Do not store keys, credentials, or sensitive data.
- If no applicable agent definition exists, use the generic workflow in `.Rule/00012_WORKFLOW.md`.
