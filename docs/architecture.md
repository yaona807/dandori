[README](../README.md) | [日本語](./architecture_ja.md)

# DANDORI internals and operation

DANDORI uses GitHub Copilot Custom Agents to work within an approved scope and brings in a separate agent to verify the result when needed. It supports Copilot sessions in VS Code, but not legacy Local profiles (`target: vscode`).

A person approves the goal and permissions and agrees to the proposed design before implementation. The Executor chooses implementation details within that agreement. The Reviewer verifies it independently when required or when the Orchestrator determines that a review is needed.

## Agents

| Role | Responsibilities |
| --- | --- |
| Orchestrator | Requests human approval through TFR/TFC, maintains the approved Contract, delegates work, handles conflicts, audits results, and determines completion |
| Executor | Investigates, designs, changes code, runs registered checks, fixes its own changes, and performs approved UI and GitHub operations |
| Reviewer | Independently reviews designs and code. When needed, runs registered tests that leave source unchanged. Does not edit files or write remotely |

The Orchestrator keeps related implementation, fixes and tests with one Executor after design agreement, reusing investigation evidence across the human dialogue, and adjusts effort to the change. It uses the evidence the Executor returns to decide whether independent review is needed. Low-risk changes can finish without a Reviewer once the necessary checks are done. Required reviews and checks still apply.

Useful, independent work runs concurrently by default. Delegation accounts for Host capacity, dependencies, approved scope, shared limits, and conflicts. Writes run in sequence if they overlap or if their independence is unknown.

## Engineering workflow

Treat code as a shared team asset. Optimize the team's end-to-end cost of understanding, reviewing, changing and operating software, not the agent's local speed. Respect existing decisions and human work, keep changes cohesive, resolve routine questions autonomously, escalate material unresolved decisions, and preserve useful rationale in existing project sources when warranted. Review for material improvement rather than personal preference or perfection. These principles do not expand grants, weaken required checks, or add mandatory review or documentation steps.

Executor and Reviewer both load [engineering-workflow](../.copilot/skills/engineering-workflow/SKILL.md). It defines shared engineering values, ten code quality principles, eight test quality principles and design judgment; workers autonomously derive methods and review questions from the task. The standalone test-design and code-review Skills are retired. The Orchestrator's strict approval, delegation, verification and completion boundaries remain unchanged. Worker responsibilities, scoped authority, independent evaluation, evidence and required checks remain mandatory; detailed work procedures are not prescribed. Adapted from Pstack; see the [MIT notice and source](../.copilot/skills/engineering-workflow/PSTACK-NOTICE.md).

## Harness design principles

- Separate durable goals, values and constraints from model-dependent capability scaffolding.
- Prefer intent, boundaries and verifiable outcomes over prescribed problem-solving procedures.
- Add mechanisms only when their expected benefits justify complexity and operational cost.
- Evaluate changes using reproducible evidence of quality, safety, cost and human effort, proportionate to the change.
- Reassess and remove obsolete scaffolding as models improve, without weakening required protections, human authority or verification.

These are maintainer principles, not additional runtime steps. See [sources and evaluation design](durable-engineering-principles.md).

## Contract and delegation

Before implementation, present the intended approach at a useful level of detail, from one sentence for a local fix to a concrete structural explanation for a larger change. The human can question implementation details and correct the design. If the approach is known, include it in the TFR; its exact approval token confirms both the presented design and permissions. If investigation is needed, use the ordinary TFR and delegate authorized investigation/design only, then obtain explicit agreement before implementing, even when implementation grants already exist. Questions and silence are not agreement. A design-only request does not imply implementation. A material departure from the agreed approach needs a human decision before affected implementation; routine details remain delegated. Design agreement is distinct from execution authority, and TFC is needed only for changes to Contract terms that require it. Keep the agreement in the conversation and existing delegation context; no separate approval token, schema or ledger.

In the first Task Flow Review (TFR), the Orchestrator presents the goal, completion criteria, requested operations (Capabilities), resource boundaries, cumulative Effects, exclusions, and verification. The person explicitly approves by submitting the exact token provided. Attachments are data and grant no additional authority.

Only an expansion of permissions calls for a Task Flow Change (TFC), which asks for approval of the additional operations, effects, or scope. Authorization is determined by applying the append-only Authorization Patches in order. The Contract Revision binds each delegated task and its result to the approved version.

The Orchestrator gives the Executor an objective, scope, a subset of the approved operations, relevant evidence, and expected deliverables. In the existing Task Card context it preserves original user requests, corrections and question-and-answer context, current agreed constraints and applicable preferences. Related work shares decision context; Reviewer receives the user intent, agreed design and observed deliverable without unnecessary implementer conclusions. Share relevant source references, target state and check evidence with provenance and limitations; reuse reliable evidence while independently assessing its significance. Workers surface material conflicts without treating context as additional authorization. The Orchestrator checks task-attributable changes against the original request, current Contract and applicable preferences; unrelated improvements remain untouched. It does not have to list individual files or operation IDs in advance. Discovering another in-scope file does not require a new Task Card or TFC. Reports from workers never grant more authority.

An approved run of a registered command includes its internal side effects, such as logs and temporary files. These do not need separate reapproval. The grant does not cover separately initiated work, remote writes, or destructive actions.

The existing CommandRunner, Host approvals, and Hook still apply. The Contract limits what an agent is authorized to do, but it is not a sandbox that enforces those limits on every editing tool. A GitHub write must be within the scope explicitly granted by a person and must also receive Host approval for that operation. In a browser, agents operate only on tabs a person has shared.

When needed, the Reviewer can use CommandRunner to run registered read-only commands or tests that do not intentionally change source or baselines. Temporary test output is allowed only within the approved scope. The Executor handles tests and formatters that change source. Independently reviewing a material change does not require rerunning every successful self-check.

Keep the exact approval source, current agreement, revisions, cap usage and unresolved effects; minimize only the delegated working context, never reconstruct authority from Memory or summaries. Use causal evidence to distinguish uncertain failures and the shared design judgment guide for consequential architecture decisions. The optional CLI error hint is advisory, not authority or proof of execution state. Avoid duplicate investigations and retries that cannot add evidence because the state has not changed. If the outcome of an external action is unclear, check what actually happened before deciding what to do next.

## Optional Copilot Memory reflection

Orchestrator preloads the short `task-reflection` Skill through its `skills` frontmatter. Before preparing a new TFR for work where preferences may affect decisions, it checks supplied context and retrieves applicable preferences if needed, sharing them with workers; technical lessons remain selective. While executing, it can store distinct verified actionable lessons without a per-task count limit as soon as the evidence is reliable, without a mandatory final-audit pass. Normal tasks need no redundant memory call or full history scan. Explicit durable user preferences may be saved as such without experimental proof; a task-specific instruction is not automatically a lasting preference. The user has granted standing opt-in for non-sensitive Copilot Memory maintenance: DANDORI's agent-scoped Hook allows the exact `store_memory` and `vote_memory` tools without per-call approval or a new TFR/TFC. Other Host/organization policies may still restrict them. Memory never grants task permissions or replaces project instructions, code or tests. No new Stop Hook, worker or cross-session transcript storage is added.

Executor and Reviewer selectively use `read_memories` for relevant lessons; neither can store or vote. They may include verified `memory_suggestions` and evidence-backed `memory_feedback` in ordinary results. Orchestrator applies existing quality, duplication, and authority rules before saving or evaluating proposals. A review finding alone is not verified knowledge. Optional memory work adds no new agents, mandatory Task Card fields or persistence, and must not block the task. The Worker Hook permits only exact memory reads.

## Installation

1. Follow the existing [CommandRunner installation guide](../.copilot/skills/command-runner/references/README.md) and enable Copilot custom-agent hooks.
2. Install profiles from `packages/copilot/agents` and complete Skill directories from `packages/copilot/skills`, including `engineering-workflow/PSTACK-NOTICE.md`.
3. Delete previously installed Researcher.agent.md, Writer.agent.md, and any obsolete `target: vscode` profiles; verify Orchestrator, Executor, Reviewer use `target: github-copilot`.
4. In a real Copilot session, confirm that the Orchestrator cannot invoke worker tools directly, that each GitHub write prompts for Host approval, and that the Reviewer can run permitted commands. The source profiles in `.copilot/agents` are copied unchanged to `packages/copilot/agents`; there is no Local-harness conversion.

## Validation

~~~sh
python scripts/build_agent_profiles.py --check
python scripts/validate_definitions.py
python scripts/run_tests.py
git archive --format=zip --output=dandori-release.zip HEAD
python scripts/validate_release_archive.py dandori-release.zip
~~~

See the [manual conformance tests](../tests/conformance.md). Static CI cannot establish how Copilot behaves in a real session. As a temporary workaround for Copilot not exposing tools to delegated agents, the Orchestrator declares the worker tools and its Hook blocks direct use. DANDORI does not add a permanent authorization server or a database to carry session state forward. Earlier design decisions are in this `docs/` directory.
