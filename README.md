# OpenCode Orchestrator

A multi-agent setup for [OpenCode](https://github.com/opencode-ai/opencode). Easy tasks go to a cheap, fast model and hard tasks go to a stronger one. Failed tasks escalate, and task state is kept in files so the agents can pick up where they stopped.

## What's inside

- **Routing**: simple tasks (CRUD, CSS) go to fast models. Harder ones (auth, AI, architecture) go to stronger models.
- **Escalation**: if a fast model fails twice, the third attempt uses a strong model.
- **State**: the plan and progress live in `tasks.yaml` and `progress.json`.
- **Knowledge**: research, API notes and rules are kept in the [Open Knowledge Format (OKF)](https://okf.md/), versioned in Git.

## Install

Your models may differ from the ones this was tried with, so the setup is built from a bootstrap prompt.

1. Clone the repository:
   ```bash
   git clone https://github.com/memayankjoshi/opencode-orchestrator.git
   cd opencode-orchestrator
   ```

2. Open OpenCode in that directory and run:
   ```text
   @opencode Read BOOTSTRAP.md and execute the 5 setup steps to build my orchestration framework.
   ```

OpenCode checks which models you have, asks which ones to use for fast and strong tasks, and writes the `plan`, `build` and subagent setup into `~/.config/opencode/`.

## Usage

**Plan mode.** Make a new project directory, open OpenCode, and talk to the `plan` agent. It copies the `.opencode/` templates into the workspace, asks clarifying questions, and writes `tasks.yaml`.

**Build mode.** Once the plan is set, switch to the `build` agent. It reads the queue, starts subagents, runs the verification commands, and updates `progress.json` until the queue is empty.
