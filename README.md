# Claude Development Workflow

Documentation and examples for using Claude as an AI-assisted development tool.

## Purpose

This repository describes a human-reviewed workflow for using Claude to assist with software development. Claude may help with code exploration, debugging, documentation, test ideas, and implementation suggestions.

AI-generated output is not automatically trusted or merged. A maintainer must review proposed changes, run appropriate checks, and approve the contribution under the project's normal rules.

## Principles

- **Human ownership:** maintainers remain responsible for all project decisions and merged changes.
- **Review before merge:** AI-generated suggestions must be inspected and validated.
- **Test changes:** run relevant automated and manual checks.
- **Protect sensitive information:** do not submit secrets, credentials, private user data, or confidential project material to an AI service.
- **Be transparent:** disclose AI assistance when required by project policy.

## Suggested workflow

1. Identify a task and its acceptance criteria.
2. Give Claude only the context needed for that task.
3. Review suggestions for correctness, security, compatibility, and project conventions.
4. Edit or reject suggestions as needed.
5. Run tests, linters, and other required checks.
6. Submit a pull request describing the changes and any AI assistance.
7. Have a maintainer review and approve the pull request.
8. Merge only after all project requirements are satisfied.

## Repository contents

- `CONTRIBUTING.md` — contribution expectations.
- `DEVELOPMENT.md` — local development and validation checklist.
- `SECURITY.md` — security reporting guidance.
- `docs/` — workflow documentation.
- `.github/` — pull request and issue templates.

## Important

This repository is a workflow/documentation starter. It does not itself integrate with Claude or automatically run AI reviews. Add implementation details only after those features actually exist.
