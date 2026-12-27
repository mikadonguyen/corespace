# .Project

Contains workspace-level project state and environment information that is not itself a reusable rule.

- [`00001_STATUS.md`](00001_STATUS.md) is the current recovery snapshot. Update it when active work, blockers, recent artifacts, next actions, Git state, or resource status changes.
- [`00002_MANIFEST.md`](00002_MANIFEST.md) records project setup, build, test, lint, validation, release, and cleanup commands plus source-of-truth precedence.
- Start here after reading `.Rule/00012_WORKFLOW.md` to recover the current project state and available commands.
- Keep reusable behavior and process rules in `.Rule`; keep project-specific active state and commands here.
