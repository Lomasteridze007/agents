# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** containing prompt templates (in Russian) for a multi-agent software development pipeline used with Claude Code and Cursor.

### Key facts

- **No source code, no dependencies, no build system, no tests, no runnable application.**
- All content is UTF-8 Markdown (`.md`) and one plain-text file (`.txt`).
- The repository defines agent roles (orchestrator, analyst, architect, planner, developer, reviewers, blocker rescuer) via prompt files numbered `00`–`10`.
- The only external tooling referenced is the Cursor `agent` CLI (`curl https://cursor.com/install`), which is used to invoke sub-agents in a target project — not in this repository itself.

### Development workflow

- There is nothing to install, build, lint, or test in this repository.
- Changes are purely textual edits to Markdown prompt files.
- Validate changes by reviewing Markdown rendering and ensuring prompts are well-structured.
- The `.gitignore` excludes `docs/implementation/` which is the default pipeline artifacts directory for projects that use these prompts.
