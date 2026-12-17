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

## Engineering quality standards

The linked references define Dandori's quality criteria, including concrete judgment criteria, trade-offs, exceptions and examples.

The overview and general engineering knowledge do not replace the applicable reference content.

Select references based on the work being performed, the decisions being evaluated and their plausible effects, not only problems already identified.

Read the applicable references before settling engineering decisions or review conclusions.

- [Code Quality](code-quality/README.md): Source code design, implementation, modification and evaluation. Read the complete guide, which contains all ten principles.
- [Test Quality](test-quality/README.md): Test design, implementation, modification, verification and evidence evaluation.
- [Design Judgment](design-judgment/README.md): Software structure, ownership, boundaries and architectural trade-offs.

Read newly applicable references as the work or understanding of its impact changes.

Do not reread content already available in your own current context. Report material reference gaps without claiming unavailable criteria were applied.

These standards define quality, not a fixed problem-solving procedure. Choose methods and investigation depth autonomously.
