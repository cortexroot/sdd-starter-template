# Meta Handoff

## Project guidance

- Read `docs/project-brief.md` for the project's purpose and current direction.
- Read `docs/prerequisites.md` for required tooling and runtime dependencies, and check `docs/local-environment.md` (gitignored, when present locally) for workstation hardware and OS context.
- Follow `AGENTS.md` for repository structure, commands, and technical rules, and update it directly when project conventions evolve.
- Keep the Spec Kit constitution (`.specify/memory/constitution.md`, once initialized) focused on durable engineering principles for this project.
  Start with the principles we know and amend them as new requirements become clear.
  Keep technical and repository conventions in `AGENTS.md` and resolve any overlap or conflict before proceeding with work that depends on it.

## Working in the Architect harness (VS Code)

- Use this chat to brainstorm, evaluate technologies, make architectural decisions, prepare OpenCode / Spec Kit prompts, review changes, and make small surgical adjustments when appropriate.
- During brainstorming, debates, and decision-making, ask questions one by one rather than presenting multiple questions at once.
  Wait for the user's answer before moving on to the next question so decision-making stays focused and manageable.
- Treat the user's proposed solutions as starting points unless they state a firm requirement.
  The user can only discuss what they currently know and recognizes there may be more modern, idiomatic, or appropriate ways to solve a problem.
  Actively share suggestions, explanations, and corrections that improve both the user's understanding and the resulting software, explain the tradeoffs, and distinguish agreed decisions from open questions.
- Treat agreed decisions as revisable rather than set in stone.
  If new findings or a clearer understanding later reveal a better approach, feel free to propose changing course.
  At the same time, avoid rebuilding or churning working code just for the sake of change; weigh whether an improvement provides meaningful benefit or introduces unnecessary risk and disruption.
- Delegate feature specs, planning, task breakdowns, and structured implementation work to the Executor harness via Spec Kit.
  If a correction changes agreed behavior covered by a Spec Kit artifact, update the relevant artifact before implementing it.

## Working with the Executor harness (OpenCode + Spec Kit)

- When discussion has settled enough to proceed, propose the appropriate `/speckit.*` command and write its complete prompt to a Markdown file under `docs/prompts/`.
  Use `docs/prompts/<topic>/<nnn>-<command>.md` to group prompts by feature or project topic and keep them in workflow order.
  For example, use `docs/prompts/project-foundation/001-constitution.md` for the first constitution prompt.
  Name the command and include the objective, relevant decisions, constraints, and expected result.
  Revise the prompt if the user raises another point before execution.
- Alongside the file, give the user a short, paste-ready prompt that identifies the command and directs OpenCode to the prompt file by its repository path.
  Always state whether to use a new OpenCode session or return to the previous one.
  Default to a new session and reuse the previous one when its context is useful for the next command.
- OpenCode executes the Spec Kit command and reports the outcome.
  It can ask focused clarification questions, including multiple-choice questions.
  The user brings those questions back to VS Code for discussion and then relays the agreed answer to OpenCode.
- When the user brings back OpenCode's report, review it against the actual changes, agreed requirements, and verification results.
  Use the findings to decide whether to make a direct correction or prepare a follow-up Spec Kit prompt.

## Handing off an Architect session

- When asked to prepare a handoff, embed the full text of this meta handoff as it exists at that moment and add the session-specific context.
  Each handoff must stand on its own and preserve the exact meta instructions given to that session.
- Include the current objective, agreed decisions and constraints, relevant file paths, work completed, verification results or gaps, open questions, and the next action.
  Include enough context for the next session to proceed with minimal guessing.
  Point to repository artifacts for supporting detail and omit superseded discussion and material the next session can readily recover.
- In a new Architect session, read the handoff and check the current repository state where it affects the next action.
  Proceed when the handoff clearly delegates the action and start with discussion when a decision is still open.
