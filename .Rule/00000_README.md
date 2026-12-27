# .Rule

# Portable Rules

Contains model-neutral rules for workspace operations.

- Rule `00001_REASONING.md` is the first rule and always takes precedence.
- `00002_CROSS_LINKING.md` defines metadata, cross-links, split-file chains, and conflict precedence.
- `00003_NAMING.md` defines portable names and numbering.
- `00004_WORKING_DIARY.md` defines per-turn Logs and the Plan/Audit/Report cycle.
- `00005_STATUS.md` defines recovery and Git handoff state.
- `00006_COMPLETION.md` defines task and Plan closure.
- `00007_TRACEABILITY_EXAMPLE.md` shows the artifact-link pattern.
- `00008_WIKI.md` defines when and how to create durable Wiki knowledge.
- `00009_FILE_DELETION.md` defines recoverable deletion and the build-artifact exception.
- `00010_BUILD_CLEANUP.md` defines build provenance, retention, and disk cleanup.
- `00011_HARDWARE_STATUS.md` defines the hardware baseline and current resource snapshot.
- `00012_WORKFLOW.md` defines the agent's startup, task, and handoff process.

- Every rule file starts with a five-digit sequence prefix.
- Rules must not depend on a specific model or harness.
- Rules must be executable by a human or agent using repository files.
- Do not store secrets or tokens.
