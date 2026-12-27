# Codebase

Contains the source trees for all projects in this workspace.

## Project Placement

- Every project gets its own numbered directory directly under `10_Codebase`: `10_Codebase/NN_<project-name>/`.
- Start each project directory with `00000_README.md` describing its purpose, source layout, commands, and links to its Specs and Plans.
- Keep project-specific source code, tests, modules, examples, scripts, configuration, and documentation together inside that project directory.
- Do not split one project's files across the shared categories below.

## Shared Workspace Resources

Use these optional top-level directories only for resources intentionally shared across multiple projects:

- [`01_Project_Template`](01_Project_Template/00000_README.md): starting structure for a new project.
- [`02_Modules`](02_Modules/00000_README.md): modules shared by multiple projects.
- [`03_Tests`](03_Tests/00000_README.md): cross-project test tools or fixtures.
- [`04_Examples`](04_Examples/00000_README.md): examples shared across projects.
- [`05_Docs`](05_Docs/00000_README.md): Codebase-wide technical documentation.
- [`06_Scripts`](06_Scripts/00000_README.md): scripts that operate across projects.
- [`07_Config`](07_Config/00000_README.md): configuration shared across projects.

If a resource belongs to only one project, keep it inside that project's directory instead.
