<p align="center">
  <img src="./assets/dandori-logo.png" alt="DANDORI logo" width="160">
</p>

<h1 align="center">DANDORI</h1>

<p align="center">
  Let GitHub Copilot agents work autonomously within human-approved boundaries.
</p>

<p align="center">
  English · <a href="./README_ja.md">日本語</a> · <a href="./LICENSE">MIT License</a>
</p>

DANDORI is an orchestration harness for GitHub Copilot Custom Agents. Once a human approves the goal, completion criteria, and permitted operations, agents investigate, design, implement, and test within those boundaries. They can adapt their approach without further approval as long as the approved scope does not expand.

## Features

- Bounded autonomy: agents adapt their approach to what they discover and resolve issues within the approved scope.
- Parallel execution: independent tasks run concurrently by default, with scheduling adjusted for dependencies and conflicting operations.
- Independent review: the Orchestrator invokes the Reviewer according to the risks and verification needs of a change. Required reviews and checks are never skipped.
- Controlled command execution: CommandRunner executes registered commands within the approved scope.
- Code quality: implementation and review follow the same [ten code quality principles](.copilot/skills/engineering-workflow/principles/README.md).

## How it works

```mermaid
flowchart TD
    U[Human] -->|Goal and approval| O[Orchestrator]
    O -->|Delegate| E[Executor]
    E -->|Results and evidence| O
    O -->|When warranted or required| R[Reviewer]
    R -->|Findings| O
    O -->|Verified results| U
```

| Agent | Role |
| --- | --- |
| Orchestrator | Requests human approval, delegates tasks, verifies results, and determines completion |
| Executor | Investigation, design, implementation, testing, and repair |
| Reviewer | Independent design and code review; no source edits or remote writes |

## Installation

### Requirements

- An environment supporting GitHub Copilot Custom Agents and agent-scoped hooks, including Copilot sessions in VS Code
- macOS, Linux, or WSL2, and Node.js for CommandRunner (native Windows is not supported)

Legacy Local harness profiles (`target: vscode`) are not supported.

### Setup

```sh
git clone https://github.com/yaona807/dandori.git
cd dandori
mkdir -p ~/.copilot/agents ~/.copilot/skills
cp packages/copilot/agents/*.agent.md ~/.copilot/agents/
cp -R packages/copilot/skills/. ~/.copilot/skills/
```

Complete the initial configuration using the [CommandRunner setup guide](.copilot/skills/command-runner/references/README.md), enable `chat.useCustomAgentHooks` in VS Code, and confirm that the hooks are loaded in Chat Diagnostics.

When upgrading an existing DANDORI installation, remove obsolete definitions such as Researcher, Writer, and Local-only profiles. See the [migration and validation details](docs/architecture.md).

## Usage

1. Select `Orchestrator` in Copilot.
2. Enter a task. For example: "Investigate why the tests are failing and make the necessary fixes."
3. Review the goal, scope, completion criteria, and verification proposed in the Task Flow Review (TFR).
4. If you agree, reply with the exact approval token provided.
5. The Orchestrator delegates the work and reports the results and verification.

If the approved scope needs to expand, the Orchestrator requests approval for the difference through a Task Flow Change (TFC).

## Safety and limitations

DANDORI's approval contract constrains how the agents are instructed to work. It is not an OS sandbox that mechanically restricts every tool. Copilot's permission settings and approvals still apply, and every GitHub write requires an explicit grant and per-call Host approval.

DANDORI operates within a session. It is not a durable workflow engine that persists execution across sessions.

## Design philosophy

Humans decide the goal and permissions; agents choose how to work within them. As models improve, unnecessary mechanisms should be removed while preserving human authority and required verification.

When changing code, DANDORI considers the effort required for the whole team to understand, review, modify, and operate it, not just the speed of the agents.

## Documentation

| Topic | Link |
| --- | --- |
| Approval, delegation, review, Memory, and operation | [Architecture and operation](docs/architecture.md) |
| Command registration and execution | [CommandRunner](.copilot/skills/command-runner/references/README.md) |
| Implementation and review principles | [Ten code quality principles](.copilot/skills/engineering-workflow/principles/README.md) |
| Harness design principles and sources | [Design principles](docs/durable-engineering-principles.md) |
| Runtime validation | [Conformance tests](tests/conformance.md) |

## Contributing

Report bugs and suggest improvements through [Issues](https://github.com/yaona807/dandori/issues). Development validation commands are in [Architecture and operation](docs/architecture.md). Static CI alone cannot guarantee agent behavior in Copilot.

## License

[MIT License](./LICENSE). Parts of the engineering workflow are adapted from Pstack. See the [license notice and source](.copilot/skills/engineering-workflow/PSTACK-NOTICE.md).

DANDORI is an independent open source project and is not an official GitHub or Microsoft project.
