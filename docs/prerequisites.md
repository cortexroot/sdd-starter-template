# Prerequisites

This document lists the shared tools, runtimes, and dependencies required to develop, build, and test this project.
Keep machine-specific hardware details and local filesystem paths in `docs/local-environment.md` (gitignored).

## Core SDD workflow tools

- **Git** — version control.
- **Architect harness** (e.g., VS Code with a frontier LLM) — brainstorming, architecture, prompt authoring, and code review.
- **Executor harness** (e.g., OpenCode with a smaller/faster model) — running structured prompt files and `/speckit.*` commands.
- **GitHub Spec Kit (`specify`)** — initialized via `specify init --here --integration opencode` (or your chosen integration).

## Project runtime & build toolchain

> Populate this section once your technology stack is selected.

- **Runtime / SDK:** `<e.g., Python 3.12+ via uv, Node 22+, Rust stable, Swift 6 / Xcode>`
- **System dependencies:** `<e.g., OS packages, native SDKs, database engines>`
- **Verification check:** `<e.g., commands contributors can run to verify their setup>`
