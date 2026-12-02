# Pstack workflow migration — phase 1

Baseline: Dandori d5dfd78bf768f06c8bb32973f58eb989eb3c51ac; upstream Pstack 398a4386fc824cb5e5aa538b156fccc93c73857a.

## Scope and rationale
Integrate the four highest-frequency outcome routes and shared engineering principles into the existing three-agent architecture. The source and generated package are byte-identical. Preserve the authorization contract, TFR/TFC schema, Task Card schema, tool lists, hooks, CommandRunner implementation, existing test/review/memory skills and model assignments. Keep the upstream MIT notice inside the distributed Skill.

## Remaining migration
- Evaluate remaining Pstack playbooks and skills individually: advanced architecture/prototypes, parallel work, competing approaches, forensics, performance, verification/formal methods and PR lifecycle. Adapt only when useful; never import Cursor-specific executable integrations blindly.
- Map overlapping instructions to the shared workflow, and remove redundant text only after checking existing conformance protections and behavior.
- Validate Copilot Skill loading and representative bug, feature, refactor and read-only tasks. Compare actual pass rate, review findings, token use, latency and approval-boundary violations against baseline; static checks are not runtime evidence.

## Acceptance
Existing static checks and release archive validation must pass. New Skill declarations and required attribution files must not drift across source and package. No merge before review and verification. Runtime results are not asserted here.
