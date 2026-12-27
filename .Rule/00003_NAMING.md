# Naming Rule

## Directories

- Numbered directories use `NN_<Directory_Name>`.
- Nested directories use `NN_<Name>`, restarting only within their parent when useful.
- Source directories in the Codebase use `NN_<Source_Name>`.

## Files

- Every Markdown file starts with a five-digit sequence prefix, except the root project introduction, which remains `README.md`.
- Format: `NNNNN_<TYPE_OR_NAME>.md`.
- Reserve `00000_README.md` for directory instructions and `00000_TEMPLATE.md` for reusable document templates.
- Start real artifacts at `00001`; do not count README or template files as project artifacts.
- For split files, keep the same stem and use sequence prefixes:
  `00001_PLAN_TOPIC.md`, `00002_PLAN_TOPIC.md`.
- Specifications use `NNNNN_<spec-name>.md`.
- Plans are grouped under `03_Spec/01_Plan/NNNNN_<spec-name>/NNNNN_<plan-name>/`.
- Logs use `NNNNN_YYYY-MM-DD_<topic>.md`.
- The project overview is named `README.md` at the workspace root.
- All directory README entrypoints use `00000_README.md`.
- Directory names use only digits, ASCII letters, and `_`, except the required special directories `.Rule`, `.Project`, `.Agent`, and `.Skill`.
- Replace spaces in directory names with `_`.
- File names use only digits, ASCII letters, `_`, and `-`, plus the required `.md` extension for Markdown.
- Replace spaces in file names with `-`.
- Transliterate accented or non-ASCII language characters to ASCII before creating names.
- Do not use dots, Unicode, symbols, or spaces in directory or file stems. Dots are allowed only in required special directory names and file extensions.
- Plan directory format: `03_Spec/01_Plan/NNNNN_<spec-name>/NNNNN_<plan-name>/`.
- Each Spec can have multiple Plan directories; each Plan has a unique five-digit identifier.
- The Plan directory carries its unique identifier within the Spec group; its primary document is `00001_PLAN.md`. IDs are scoped by repository-relative path.
- Project directory format: `10_Codebase/NN_<project-name>/`.
- Logs are immutable: create a new file for each meaningful turn; never revise a prior turn entry.
