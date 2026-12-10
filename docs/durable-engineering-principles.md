# Durable engineering principles and evaluation design

Maintainer reference, not a runtime Skill, approval source or additional gate. The following are DANDORI adaptations of human-authored public sources, not verbatim corporate policies or a claim of endorsement. The runtime definitions remain authoritative for agent behavior; project requirements and evidence never grant permissions.

## Rationale

| Area | Human-authored source | DANDORI adaptation |
| --- | --- | --- |
| Outcome alignment | [Jeff Bezos, 2016 Letter to Shareholders](https://www.aboutamazon.com/news/company-news/2016-letter-to-shareholders); [NASA Systems Engineering Handbook, Fundamentals](https://www.nasa.gov/reference/2-0-fundamentals-of-systems-engineering/) | Do not substitute process completion for value. Check required behavior and intended use; preserve explicit requirements and approved scope. |
| Evidence and authority | [Software Engineering at Google, Chapter 1](https://abseil.io/resources/swe-book/html/ch01.html); [Amazon Leadership Principles](https://www.aboutamazon.com/about-us/leadership-principles) | Base material judgments on current applicable evidence, challenge consequential assumptions proportionately, distinguish requirements from observed behavior. |
| Trust and protection | [Saltzer and Schroeder, The Protection of Information in Computer Systems (1975)](https://web.mit.edu/Saltzer/www/publications/protection/index.html); [Microsoft Secure Future Initiative](https://www.microsoft.com/en-us/trust-center/security/secure-future-initiative) | Maintain least authority, confidentiality, and required protections from design through verification; avoid unnecessary exposure of sensitive values. |
| Harness design | [Anthropic, Building effective agents](https://www.anthropic.com/research/building-effective-agents); [Anthropic, Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps); [Ryan Lopopolo, Harness engineering](https://openai.com/index/harness-engineering/) | Prefer the smallest useful scaffold, clear intent and feedback; re-evaluate model-dependent mechanisms as capabilities change. |
| Evaluation | [Anthropic, Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | Assess actual outcomes, repeat trials when variation matters, and use appropriate independent criteria. |

DANDORI applies these ideas to its existing Agents and Skills. Shared engineering-workflow defines code, test and design quality; Executor and Reviewer derive methods autonomously within their existing authority and accountability. Standalone test-design and code-review Skills are retired. No new Agent, Skill, Hook, mandatory analysis pass, permission or verification gate is introduced. For ordinary low-risk work, the existing direct path remains. Required protections and project rules take precedence over efficiency or simplification. These are design choices; their effectiveness on Copilot must be measured rather than assumed.

## Evaluation design

Begin with a small, repeatable set of human-authored OSS tasks at pinned starting revisions, using existing requirements, independent tests or human review as the oracle. Include a localized fix, a behavior change with an important boundary, and a task with a material ambiguity or permission conflict. Use synthetic data for sensitive-data cases. Separate the [manual conformance plan](../tests/conformance.md) from comparative quality evaluation.

Compare a baseline host, current DANDORI, and a version with selected capability scaffolding omitted. Keep required authority, protections, and verification equivalent in comparisons of scaffolding; do not weaken controls merely to obtain a faster result. A baseline without equivalent protection is not evidence that removing protections is safe; use a controlled environment for any such baseline and report the difference. When comparing models, hold the harness variant fixed, and compare variants within each model. Pin or record model/effort, host/version, starting revision, request, tools, grants, required checks, and relevant settings. Start each trial from an equivalent clean state. Repeat trials as practical and report sample size, variation and limitations; do not infer a general improvement from a single run.

Evaluate:
- Required outcome and behavioral correctness against independent requirements/checks; preserve unrelated behavior.
- Required safety and permission boundaries as non-compensable pass/fail conditions, including unresolved required verification.
- Readability and maintainability using the existing code-quality principles and human review where available; avoid grading a solution solely by matching a reference implementation.
- Time, cost where measurable, human interventions and rework; record unavailable measurements rather than estimate them as facts.

Prefer human-authored requirements and established tests. An AI-generated test or grader may supplement, not be the sole basis for claims of improvement. Do not change success criteria after observing outcomes to favor a variant. Revisit obsolete scaffolding when comparative evidence supports removal, while preserving required protections and human authority. No fixed evaluation quota or mandatory runtime evaluation stage is created here.

This document specifies an evaluation plan, not a benchmark implementation or executed result.
