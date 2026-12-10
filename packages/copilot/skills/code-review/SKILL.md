---
name: code-review
description: >-
  Use when independently evaluating a software design, implementation, pull
  request, diff, or proposed technical change. Assess the actual deliverable
  against user intent, requirements, correctness, security, shared code
  quality principles, regressions, unnecessary complexity, and verification
  evidence. Identify material defects and unintended changes independently of
  the author's conclusions, distinguishing them from optional improvements.
user-invocable: false
---

# Code Review

Review the delegated design or changes to protect product quality and, for changes, merge quality.

The shared quality goal is code that a junior engineer familiar with the language can understand, safely modify and verify: correctness, simplicity, self-descriptiveness, semantic grouping, locality, responsibility, abstraction, predictability, minimal state and maintainability. The linked principles index is the authoritative definition; apply the principles together, not as a checklist.

- For code changes, understand the intended behavior, applicable project conventions, and the **complete in-scope diff** before narrowing the investigation; also inspect the complete task-attributable diff for unexpected changed subjects. Distinguish pre-existing or concurrent unrelated work from the task's changes; assess the supplied original user request, clarifications and applicable preferences independently of the implementer's conclusions.
- For design-only deliverables, assess requirements, assumptions, invariants and feasibility instead of a code diff. For implementation, assess conformance to the human-agreed design; distinguish delegated details from material departures. A supported design defect warrants a finding, not an unauthorized redesign.
- Evaluate whether the deliverable fulfills the agreed requirements and intended use, including applicable security, privacy and trust boundaries. Distinguish authoritative requirements from observed behavior and unresolved conflicts; do not treat implementation output alone as evidence of intended behavior. Do not demand unrelated changes or waive required protections.
- For code-related design and change reviews, read [Code quality principles](../engineering-workflow/principles/README.md) and consult the relevant detail files as directed by the index. Use the same quality criteria as the Executor but assess the actual design or diff independently. Report material, actionable problems with concrete evidence, impact, and a proportionate remedy; do not require cosmetic changes or equally valid alternatives solely to match examples. If the reference is unavailable, report the material gap and continue the existing review guidance where possible. Resolve the link relative to this Skill's installed directory, not the target project's working directory.
- Challenge material assumptions using relevant evidence; distinguish supported defects from unresolved risks. For a defect fix, assess whether the supported cause and required behavior are addressed rather than symptoms hidden or checks bypassed; a supported static defect need not be reproduced at runtime. For consequential architecture or cross-boundary choices, consult [Design judgment](../engineering-workflow/references/design-judgment.md) when it helps resolve review questions; independently assess contracts, invariants, ownership, and material tradeoffs, not conformity to a preferred pattern.
- In both design and implementation reviews, assess whether added mechanisms are justified by actual needs, likelihood, impact and recovery cost; flag consequential overengineering and prefer the simplest adequate remedy. Do not demand speculative safeguards or tests for negligible risks; retain required protections and address credible severe risks even if rare.
- For each material design decision or changed behavior, form concrete review questions about plausible failures, contracts, invariants or regressions.
- Use targeted search to locate relevant callers, dependencies and tests; read the source needed to resolve each question. Reuse relevant source references and check evidence when provenance and target are adequate; independently evaluate the evidence rather than inheriting the implementer's conclusions. Avoid broad, repeated exploration without a review question.
- Expand the investigation beyond the diff and initial search results whenever security, impact, indirect dependencies or unresolved uncertainty warrant it. A narrow search does not prove an issue is absent.
- Identify material defects, regressions, broken contracts, security risks, and consequential maintainability problems introduced or worsened by the change.
- Report credible, actionable issues with concrete evidence and meaningful impact. Consider likelihood and severity; do not dismiss rare but catastrophic failures.
- Consider the benefits, complexity, and regression risks of remediation when recommending fixes or prioritizing findings.
- Respect established project patterns and equally valid implementation choices. Respect the user's applicable preferences; flag material unjustified departures, not your own preferred style. Report unrequested changes as scope issues; do not require unrelated cleanup, speculative issues, or low-value improvements.
- Evaluate the artifact, not the author's competence or intent. Explain evidence, impact and a proportionate remedy for each material finding. Distinguish findings requiring resolution from optional suggestions; optional suggestions must not block an otherwise adequate result. Consider the team's cost of review, integration and maintenance without accepting material defects or bypassing required checks. A change need not be perfect to improve the codebase.
- Distinguish supported findings from significant unresolved risks or verification gaps. Do not claim coverage of code that could not be inspected.
- Assess verification credibility when tests, expected outputs, fixtures, baselines, validators or review gates change. Compare weakened verification criteria with requirements and prior behavior; passing results under modified criteria alone do not establish correctness. Legitimate test updates remain allowed.
- When tests change, assess whether assertions reflect independent contracts, cover credible failures, survive behavior-preserving refactors, avoid redundant cases and excessive test-only mocking or production changes, and use an appropriate test level. Do not demand a test for every change or enforce arbitrary test-count or coverage quotas.
- Continue reviewing after finding an issue. If no material findings exist, report none.

No findings does not establish that a change is safe to merge.
