# AGENTS.md

## Cursor Cloud specific instructions

### What this repository is
This is a **documentation-only repository**: a library of Russian-language AI
agent prompts (Markdown) describing a multi-agent software-development workflow
(orchestrator + analyst, reviewers, architect, planner, developer, code
reviewer, blocker rescuer). The numbered files `00_*.md` … `10_*.md` are the
prompts; `README.md` explains how they fit together. There is **no application
source code, package manifest, build system, automated tests, or linter** in
this repo.

### Build / test / run / lint
There is nothing to build, test, run, or lint. Do not look for `package.json`,
`requirements.txt`, a `Makefile`, CI configs, or git hooks — none exist and none
are required. Editing the Markdown files is the entire "development" workflow.

### How the prompts are actually used (the "product")
The prompts are consumed by the Cursor/Claude **`agent` CLI**, not run from this
repo. Per `README.md`, a user installs the CLI (`curl https://cursor.com/install`),
runs `agent login`, then invokes roles with
`agent -f --model <model> -p "<contents of role file> <inputs>"`. Pipeline
artifacts default to `docs/implementation/` (see `.gitignore`). Running the CLI
end-to-end requires an authenticated Cursor account, so it cannot be exercised in
a fresh cloud VM without credentials.

### Useful consistency check
The meaningful validation for this repo is confirming the prompt set is complete
and the cross-references between `README.md`, `01_orchestrator.md`, and the
numbered role files are intact (all `NN_*.md` files referenced actually exist).
