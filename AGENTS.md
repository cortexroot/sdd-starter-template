# AGENTS.md - Repository Rules & Conventions

This file defines repository-specific rules, workflow boundaries, and engineering conventions for AI coding assistants working in this project.
Keep durable engineering principles in the Spec Kit constitution (`.specify/memory/constitution.md`) and keep concrete repository rules, commands, and paths here.

## Workflow boundaries (Two-Harness SDD)

- **Architect harness (e.g., VS Code + frontier model):** Brainstorming, architecture decisions, technology evaluation, writing exact prompt files under `docs/prompts/`, reviewing outputs, and making small surgical fixes.
- **Executor harness (e.g., OpenCode + Spec Kit):** Executing `/speckit.*` commands and structured implementation tasks from versioned prompt files in `docs/prompts/<topic>/<nnn>-<command>.md`, returning concise reports for review.

## Directory conventions

- `docs/project-brief.md` - Project vision, scope boundaries, target users, and architecture direction.
- `docs/prerequisites.md` - Required runtimes, toolchains, and setup steps shared across contributors.
- `docs/local-environment.md` - Gitignored local machine snapshot (OS, hardware, local paths).
  Never commit this file.
- `docs/handoffs/` - Session handoffs anchored by `000-meta-handoff.md`, plus numbered session handoffs (`001-*.md`, `002-*.md`, ...).
- `docs/prompts/` - Versioned executor prompt files organized as `docs/prompts/<topic>/<nnn>-<command>.md`.
- `.specify/` - GitHub Spec Kit constitution, feature specs, plans, and tasks (created when you run `specify init`).

## Build, lint, and test commands

> Replace these placeholders once you choose your project's language and toolchain.

- **Install dependencies:** `<e.g., uv sync / npm install / cargo fetch>`
- **Run tests:** `<e.g., uv run pytest / npm test / cargo test>`
- **Lint / format:** `<e.g., uv run ruff check . / npm run lint>`
- **Build / run:** `<e.g., uv run myapp / npm run build>`

## Language and toolchain rules

> Add language-specific and framework-specific conventions here once your stack is selected (for example, package-manager discipline, static typing, formatting, CLI conventions, or test markers).

# General Engineering Guidelines

Follow the more specific project rule when applicable, and ask before proceeding if instructions genuinely conflict.

## Writing and repository hygiene

- Use a plain hyphen (`-`) rather than an em dash in prose you write.
  Preserve punctuation in quotations, source material, code, and approved translations.
- Do not manually edit generated files; regenerate them instead.
- In Markdown files, place each sentence on its own line to keep diffs readable.

## Spec-driven workflow

- Treat the active specification and plan in `docs/` (or the active Spec Kit artifacts) as the source of truth.
- Do not invent unrequested features or expand scope beyond the active spec.
- When a spec requirement conflicts with platform or toolchain constraints, stop and surface the conflict before working around it.
- If a code change alters behavior covered by a Spec Kit artifact, update the relevant artifact before or alongside the implementation.

## Engineering decisions

- Prefer the simplest solution that meets the actual requirements; avoid speculative abstractions and unnecessary dependencies.
- Prefer standard libraries and built-in platform tools over third-party packages unless a package solves a substantial, non-trivial problem.

## Bug fixes and verification

- Reproduce and understand the reported failure before changing code whenever practical.
  Prefer a failing regression test at the appropriate level; use end-to-end testing when the bug depends on the real user journey or integration between components.
- If reproduction is impossible, document the available evidence and uncertainty before implementing a fix.
- Verify that the fix addresses the root cause.

## Scope and quality

- Review user-facing changes against the requirements before marking work complete.
- Fix defects introduced by the current work.
  Report unrelated defects, lint failures, test failures, and flaky tests; request approval before expanding the task to resolve them.
- Never hide failures, weaken assertions, or delete tests merely to make checks pass.

## Security and artifact safety

- Never invoke shell-interpolated subprocesses with dynamic or untrusted input.
  Pass explicit argument lists, check return codes, and handle timeouts cleanly.
- Validate and resolve user-supplied file paths before reading or writing files.
- Never log or commit secrets, API keys, credentials, `.env` files, `docs/local-environment.md`, generated build artifacts, downloaded model weights, or local caches to Git.

# Git Commits

- Before committing, run the project's CI or verification checks (format, lint, type check, tests) and ensure they pass with zero errors.
  Prefer a single entry point (such as `make ci-check` or a task runner script) once the project scaffold is initialized.
- Write commit messages in English, following Conventional Commits 1.0.0: `<type>(<optional scope>): <description>`.
- Use one of these types: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `style`, `build`, `ci`, `chore`, `revert`.
- Start the description in lowercase, use the imperative mood, and do not end it with a period.
  Keep the subject line at 72 characters or fewer.
- Use a scope when it adds clarity, for example the affected module: `fix(auth): handle expired two-factor challenge session`.
- Use the body to explain why a change was made, not what the diff already shows.
- Mark breaking changes with `!` after the type or scope, or with a `BREAKING CHANGE:` footer.
- Do not add AI-agent names, co-author trailers, or other AI-attribution metadata unless explicitly requested.

# Privileged Commands

If a task requires elevated, administrator, root, or `sudo` privileges:

1. Do not execute privileged commands yourself or attempt alternative privilege escalation.
2. Stop before the privileged operation and provide the required commands in a short, ordered list.
3. Briefly explain why each command is necessary.
   Preserve dependencies and execution order.
4. Do not weaken filesystem permissions, `sudo` configuration, or other security controls to bypass privilege restrictions.
5. Wait for the user to confirm that the commands completed successfully.
6. Verify the resulting state using non-privileged commands where possible, then continue.

Never assume a privileged command succeeded without user confirmation.
