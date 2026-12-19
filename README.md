# SDD Starter Template

A clean, technology-agnostic starter repository for **Spec-Driven Development (SDD)** using the two-harness Architect + Executor workflow (VS Code + OpenCode + GitHub Spec Kit, or equivalent tools).

## What's included

```text
.
├── .gitignore                        # Ignores docs/local-environment.md, .env, and OS/editor noise
├── AGENTS.md                         # Repository conventions, workflow rules, and command placeholders
├── README.md                         # This quickstart guide
└── docs/
    ├── project-brief.md              # Project vision, goals, and scope boundaries template
    ├── prerequisites.md              # Shared runtime & toolchain prerequisites template
    ├── local-environment.example.md  # Example for creating gitignored docs/local-environment.md
    ├── handoffs/
    │   └── 000-meta-handoff.md       # Durable two-harness operating instructions for session handoffs
    └── prompts/
        └── README.md                 # Naming convention & template for versioned executor prompts
```

> **Note:** `.specify/` and `.opencode/` are intentionally omitted from this template so you always initialize the latest version of GitHub Spec Kit with your preferred executor integration.

## Quickstart

1. **Create your project from this template** (via GitHub's *Use this template* button, or clone and reinitialize Git):
   ```bash
   git clone <this-repo-url> my-project
   cd my-project
   rm -rf .git && git init -b main
   ```
2. **Initialize GitHub Spec Kit** for your executor harness (OpenCode shown below):
   ```bash
   specify init --here --integration opencode
   ```
3. **Create your local machine snapshot** (gitignored):
   ```bash
   cp docs/local-environment.example.md docs/local-environment.md
   ```
   Fill in your OS, hardware, and installed tool versions in `docs/local-environment.md`.
4. **Start your first Architect session** in VS Code:
   - Point your Architect assistant to `docs/handoffs/000-meta-handoff.md` and `docs/project-brief.md`.
   - Brainstorm your product vision, let the Architect help evaluate idiomatic stacks, update `docs/project-brief.md`, and author your first prompt (`docs/prompts/project-foundation/001-constitution.md`).
5. **Execute in OpenCode** using the paste-ready prompt pointing to your file under `docs/prompts/`, then review the result back in VS Code.
