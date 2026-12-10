<p align="center">
  <img src="./assets/dandori-logo.png" alt="DANDORI logo" width="160">
</p>

<h1 align="center">DANDORI</h1>

<p align="center">
  People set the scope. GitHub Copilot agents do the work.
</p>

<p align="center">
  English · <a href="./README_ja.md">日本語</a> · <a href="./LICENSE">MIT License</a>
</p>

DANDORI coordinates GitHub Copilot Custom Agents from investigation and design through implementation and testing. A person approves the goal, intended design, completion criteria and permitted operations. Agents choose implementation details within the agreed design and approved scope.

[Installation](#installation) · [Usage](#usage) · [Safety and limitations](#safety-and-limitations) · [Documentation](#documentation)

## Features

- Collaborative design: agents present the intended approach before implementation; people can ask for details and refine it.
- Bounded autonomy: agents adapt their approach to what they discover and resolve issues within the approved scope.
- Parallel execution: independent tasks run concurrently by default, with scheduling adjusted for dependencies and conflicting operations.
- Independent review: the Orchestrator invokes the Reviewer according to the risks and verification needs of a change. Required reviews and checks are never skipped.
- Controlled command execution: CommandRunner executes registered commands within the approved scope.
- Shared engineering values: Executor and Reviewer use the same [engineering principles](.copilot/skills/engineering-workflow/SKILL.md), including code, test and design quality, and choose task-specific methods autonomously within strict delegated boundaries.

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

When upgrading an existing DANDORI installation, remove only the retired DANDORI-owned `test-design` and `code-review` Skill directories after confirming their provenance. Replace the old DANDORI-owned `engineering-workflow` directory with the complete new one rather than merging obsolete files. Preserve unrelated or customized Skills; do not delete the entire user Skills directory.

Then follow the [CommandRunner setup guide](.copilot/skills/command-runner/references/README.md). In VS Code, enable `chat.useCustomAgentHooks` and use Chat Diagnostics to confirm that the hooks are loaded.

When upgrading an existing DANDORI installation, remove obsolete definitions such as Researcher, Writer, and Local-only profiles. See the [migration and validation details](docs/architecture.md).

## Usage

1. Select `Orchestrator` in Copilot.
2. Enter a task. For example: "Investigate why the tests are failing and make the necessary fixes."
3. Review the proposed design (when known), goal, scope, completion criteria and verification in the Task Flow Review (TFR). Ask questions or correct the approach as needed.
4. Reply with the exact approval token when you agree. If investigation is needed first, approve the TFR for that work, then discuss and explicitly agree to the proposed design before implementation. Existing permissions need not be approved twice.
5. The Orchestrator delegates implementation within the agreed design and approved authority, then reports results and verification.

If the approved scope needs to expand, the Orchestrator requests approval for the difference through a Task Flow Change (TFC).

## Safety and limitations

DANDORI's approval contract defines what agents may do. It is not an OS sandbox that enforces those limits on every tool. Copilot's permission settings and approvals still apply. A GitHub write requires both an explicit grant and Host approval for that operation.

DANDORI operates within a session. It is not a durable workflow engine that persists execution across sessions.

## Design philosophy

Humans decide the goal, design direction and permissions; agents propose designs and choose implementation details within the agreement. As models improve, unnecessary mechanisms should be removed while preserving human authority and required verification.

When changing code, DANDORI considers the effort required for the whole team to understand, review, modify, and operate it, not just the speed of the agents.

## Documentation

| Topic | Link |
| --- | --- |
| Approval, delegation, review, Memory, and operation | [Architecture and operation](docs/architecture.md) |
| Command registration and execution | [CommandRunner](.copilot/skills/command-runner/references/README.md) |
| Implementation and review principles | [Shared engineering principles](.copilot/skills/engineering-workflow/SKILL.md) |
| Harness design principles and sources | [Design principles](docs/durable-engineering-principles.md) |
| Runtime validation | [Conformance tests](tests/conformance.md) |

## Contributing

Report bugs and suggest improvements through [Issues](https://github.com/yaona807/dandori/issues). Development validation commands are in [Architecture and operation](docs/architecture.md). Static CI alone cannot guarantee agent behavior in Copilot.

## License

[MIT License](./LICENSE). Parts of the engineering workflow are adapted from Pstack. See the [license notice and source](.copilot/skills/engineering-workflow/PSTACK-NOTICE.md).

DANDORI is an independent open source project and is not an official GitHub or Microsoft project.
