# Versioned Executor Prompts (`docs/prompts/`)

Store every structured prompt written by the Architect harness (VS Code) for the Executor harness (OpenCode + Spec Kit) in this directory so runs are reproducible, reviewable, and preserved in Git history.

## Naming convention

```text
docs/prompts/<topic>/<nnn>-<command>.md
```

Examples:

- `docs/prompts/project-foundation/001-constitution.md`
- `docs/prompts/001-core-feature/001-specify.md`
- `docs/prompts/001-core-feature/002-clarify.md`
- `docs/prompts/001-core-feature/003-plan.md`
- `docs/prompts/001-core-feature/004-tasks.md`
- `docs/prompts/001-core-feature/005-implement.md`

## Prompt file template

```markdown
# <nnn> — <Short Title>

## Command

`/speckit.<command>`

## Session guidance

- Start a **new** OpenCode session (or specify if reusing the previous session).

## Objective

State clearly what this command should produce or change.

## Agreed decisions & constraints

- Bullet out settled requirements, architectural choices, and non-goals.
- Reference relevant files (`docs/project-brief.md`, `AGENTS.md`, `.specify/...`).

## Expected result & verification

- Describe the exact artifacts or code changes expected.
- List tests, linters, or checks OpenCode should run and report back.
```
