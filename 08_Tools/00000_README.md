# Tools

Contains reusable utilities and tools that support workspace-wide agent or human workflows.

- Tool directory format: `NN_<tool-name>/`.
- Tool documentation format: `NNNNN_<tool-topic>.md`.
- Describe purpose, inputs, outputs, dependencies, usage, and validation.
- Keep project-specific source, build, and maintenance scripts inside the owning project directory under `10_Codebase`.
- Use `10_Codebase/06_Scripts` only for scripts shared across projects.
- Do not contain credentials or sensitive environment data.
