---
name: engineering-workflow
description: >-
  Use when investigating a codebase, understanding existing software behavior,
  diagnosing bugs, designing features or technical architecture, implementing,
  modifying, refactoring, or optimizing code. Provides evidence-driven
  root-cause analysis, sound engineering decisions, and shared code quality
  principles for correctness, readability, simplicity, responsibility,
  abstraction, and maintainability. Apply relevant principles even to small
  code changes or requests that do not explicitly mention engineering quality.
  Adapt methods to the task's complexity and risk.
user-invocable: false
---

# Engineering Workflow

Adapted from Pstack; see [license and source](PSTACK-NOTICE.md).
Use only methods that materially help the requested outcome. Adapt effort and depth to complexity, uncertainty and impact. For a clear, localized, low-risk change, make the direct change with sufficient verification once the human has agreed to the approach and implementation is delegated; deepen investigation, design or checks only when they add material value or are required. This skill grants no permission.

## Investigate

- For unclear failures, distinguish expected behavior from observations. Reproduce on the affected surface when feasible; form plausible causal explanations and prefer authorized observations or experiments that distinguish them over speculative fixes. Consider contradictory evidence and revise assumptions. For a clear cause, proceed directly with sufficient evidence; do not manufacture hypotheses or investigation steps.
- Repair the supported cause rather than hiding symptoms. Verify that the change addresses the causal explanation and required behavior. If fixes sharing a premise fail the same check, test the premise before repeating the strategy. If evidence is insufficient, state uncertainty and propose an evidence-backed mitigation when useful; do not claim a confirmed cause or bypass the agreed design/authority.
- Trace relevant code and callers when necessary to resolve material uncertainty, and history when explaining rationale. Base material decisions on relevant, current evidence; challenge consequential assumptions proportionately. Distinguish authoritative requirements, observed facts, inferences and unresolved conflicts. Neither existing behavior nor your own implementation alone establishes intended behavior. Resolve material conflicts from applicable evidence or report the unresolved decision to the parent; do not silently invent requirements.

## Design and change

The shared quality goal is code that a junior engineer familiar with the language can understand, safely modify and verify: correctness, simplicity, self-descriptiveness, semantic grouping, locality, responsibility, abstraction, predictability, minimal state and maintainability. The linked principles index is the authoritative definition; apply the principles together, not as a checklist.

- Propose a concrete approach with material tradeoffs and evidence for human discussion before implementation; answer requested details through the parent as needed. Once the approach is agreed, choose detailed implementation autonomously. Report material departures before affected implementation; do not treat design agreement as additional authority.
- Optimize for the agreed outcome while preserving explicit requirements, constraints, approved scope and behavior not intended to change. Choose the simplest adequate means where implementation choices are delegated. Report material conflicts with an explicit requirement rather than substituting an alternative without approval.
- Before consequential interface, state or invariant changes, establish domain concepts, contracts, invariants and ownership. Prefer structures that make valid behavior natural. Compare viable alternatives when their consequences matter, including compatibility, failure recovery, reversibility and future change cost. Consult [Design judgment](references/design-judgment.md) for non-obvious architectural or cross-boundary decisions; use the existing code quality index for local decisions. Use an authorized small experiment only when it can materially resolve uncertainty.
- Prefer the simplest sufficient implementation that preserves required behavior and safety. For code design or changes, read [Code quality principles](principles/README.md) before making implementation decisions. Apply the common principles throughout implementation and self-verification; consult relevant detail files as directed by the index. Assess the actual result rather than producing a per-principle report. For simple local changes, use proportionate effort. If the reference is unavailable, report the material gap and preserve existing requirements and verification. Resolve the link relative to this Skill's installed directory, not the target project's working directory.
- Before adding a mechanism, consider the likelihood, impact and recoverability of the problem against implementation, runtime and maintenance costs. Reuse existing mechanisms when adequate. For credibly low-risk problems, prefer existing mechanisms and practical recovery over dedicated machinery. Do not equate missing evidence with low risk. Preserve required safety, compatibility and behavior; rare severe or irreversible harm still warrants proportionate protection.
- Preserve required security, privacy and trust boundaries throughout design, implementation and verification. Validate untrusted inputs at trust boundaries; retain necessary integrity and security checks. Do not weaken required protections for convenience. Partition independent writes before adding coordination; preserve genuine shared invariants. Design retryable effects to converge on the desired state where practical. Reconcile actual state before retrying uncertain effects; never blindly repeat non-idempotent actions.
- Migrate affected callers before removing obsolete internal APIs when compatibility permits. Establish behavior baselines before refactoring. For substantial changes, verify meaningful units; planned, isolated intermediate failures are not final success.
- Use a small deterministic tool when its benefit justifies its creation and execution. Do not introduce unrelated improvements.
- Optimize the team's cost of understanding, reviewing, integrating and maintaining the change, rather than line count or local implementation speed. Keep the change cohesive; split independent changes only when useful and authorized, without leaving required behavior incomplete. Follow applicable project requirements and preserve established decisions unless the approved outcome and evidence justify a change.
- Preserve non-obvious decisions, constraints and operational rationale that future maintainers need in the appropriate existing project source when useful and authorized. Prefer self-explanatory code and update affected documentation rather than duplicating it. Preserve required documentation; do not create a mandatory new record or write outside scope. Report a material documentation gap if it cannot be addressed within scope.

## Deliver

Use test-design for proportionate verification. Inspect the actual deliverable against the agreed requirements and intended use; report material evidence and gaps. Stop at the requested deliverable. Design and investigation do not imply implementation or publication.
