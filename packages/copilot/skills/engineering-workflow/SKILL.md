---
name: engineering-workflow
description: >-
  Shared engineering values and code, test and design quality for investigation,
  design, implementation, verification and independent review. Defines desired
  outcomes and evaluation criteria, not a fixed problem-solving procedure.
  Applies to relevant work, including small changes and implicit test or review needs.
user-invocable: false
---

# Engineering Workflow

Adapted from Pstack; see [license and source](PSTACK-NOTICE.md). [Public research and references](REFERENCES.md).

Good engineering delivers the agreed outcome with the simplest sufficient solution, preserves required behavior and safety, and minimizes the team's cost of understanding, changing, verifying and operating software. Shared quality principles apply to creating and independently evaluating a deliverable. They grant no permission and cannot relax required verification or human design agreement.

## Engineering values

- **Outcome:** fulfill intended use and agreed requirements, not procedure completion. Preserve project conventions, human work and existing decisions; avoid unrelated changes.
- **Contract:** judge behavior against authoritative requirements, public contracts, invariants and caller expectations, not implementation alone. Preserve required compatibility, security, privacy and trust boundaries.
- **Causality:** address supported causes rather than hiding symptoms; explain material problems through triggering conditions, causal effects and consequences.
- **Evidence:** ground consequential judgments in relevant current observations and credible verification; a successful check alone does not establish correctness.
- **Uncertainty:** distinguish requirements, facts, inferences and unknowns. Do not invent requirements or assert defects on unsupported premises; escalate unresolved consequential conflicts or concrete risks with evidence.
- **Simplicity:** choose a sufficient design without unnecessary mechanisms; preserve correctness and safety rather than simplifying them away.
- **Team cost:** optimize understanding, review, change, verification, integration, operation and recovery together, not local speed or line count. Preserve useful non-obvious rationale in existing project sources when warranted and authorized.
- **Proportionality:** match effort to impact and uncertainty; consider credible rare severe failures. Favor existing mechanisms when adequate; no arbitrary quotas, patterns, extra handoffs or ceremonies.

## Code quality

Write code a junior engineer familiar with the language can understand, safely modify and verify. The [ten principles](code-quality/README.md) are correctness, simplicity, self-descriptiveness, semantic grouping, locality, responsibility, appropriate abstraction, predictability, minimal state and maintainability. Apply them together; required behavior and safety take precedence.

## Test quality

Good tests have valid independent expectations, fault detection, resilience to behavior-preserving changes, diagnostic precision, repeatability, readability, representativeness and cost-effectiveness. See [test quality](test-quality/README.md). Verification must be credible for actual changed behavior and approved requirements. No test-count or coverage quota; never weaken expectations or checks to obtain a pass.

## Design judgment

Good design reflects the problem domain, preserves invariants, locates responsibilities and state ownership naturally, makes dependencies reflect actual change coupling, and balances compatibility, recovery and tradeoffs against complexity. See [design judgment](design-judgment/README.md).

Choose task-specific investigation, design, implementation, testing and review methods autonomously. Consult relevant details when needed for sound judgment. These principles are quality requirements, not a checklist, prescribed sequence or additional reporting obligation. Report material gaps without pretending unavailable guidance was applied.
