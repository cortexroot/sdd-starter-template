# AGENTS.md — Repository Rules & Conventions

This file defines repository-specific rules, workflow boundaries, and technical conventions for AI coding assistants working in this project. Keep durable engineering principles in the Spec Kit constitution (`.specify/memory/constitution.md`) and keep concrete repository rules, commands, and paths here.

## Workflow boundaries (Two-Harness SDD)

- **Architect harness (e.g., VS Code + frontier model):** Brainstorming, architecture decisions, technology evaluation, writing exact prompt files under `docs/prompts/`, reviewing outputs, and making small surgical fixes.
- **Executor harness (e.g., OpenCode + Spec Kit):** Executing `/speckit.*` commands and structured implementation tasks from versioned prompt files in `docs/prompts/<topic>/<nnn>-<command>.md`, returning concise reports for review.

## Directory conventions

- `docs/project-brief.md` — Project vision, scope boundaries, target users, and architecture direction.
- `docs/prerequisites.md` — Required runtimes, toolchains, and setup steps shared across contributors.
- `docs/local-environment.md` — Gitignored local machine snapshot (OS, hardware, local paths). Never commit this file.
- `docs/handoffs/` — Session handoffs anchored by `000-meta-handoff.md`, plus numbered session handoffs (`001-*.md`, `002-*.md`, ...).
- `docs/prompts/` — Versioned executor prompt files organized as `docs/prompts/<topic>/<nnn>-<command>.md`.
- `.specify/` — GitHub Spec Kit constitution, feature specs, plans, and tasks (created when you run `specify init`).

## Build, lint, and test commands

> Replace these placeholders once you choose your project's language and toolchain.

- **Install dependencies:** `<e.g., uv sync / npm install / cargo fetch>`
- **Run tests:** `<e.g., uv run pytest / npm test / cargo test>`
- **Lint / format:** `<e.g., uv run ruff check . / npm run lint>`
- **Build / run:** `<e.g., uv run myapp / npm run build>`

## Repository hygiene

- Never commit secrets, API keys, credentials, or `docs/local-environment.md`.
- Update `docs/project-brief.md`, `docs/prerequisites.md`, and this `AGENTS.md` whenever architecture or tooling decisions change.
- If a code change alters behavior covered by a Spec Kit artifact, update the spec artifact before or alongside the implementation.
