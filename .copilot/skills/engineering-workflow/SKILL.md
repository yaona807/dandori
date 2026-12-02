---
name: engineering-workflow
description: Select proportionate engineering workflows and evidence-based design, repair, and verification methods within existing authorization.
user-invocable: false
---

# Engineering workflow

Adapted from Pstack; see [upstream notice and license](references/UPSTREAM.md). This Skill guides methods only. It grants no tools, capabilities, scope, external effects, delegation, or permission. Existing approval, Hook, CommandRunner, role boundaries, and explicit exclusions take precedence. Never block on reversible choices **inside the approved boundary**; missing permission is not a reversible choice.

## Route work

Classify by intended outcome, not file type. Use the relevant section in [playbooks](references/playbooks.md): investigation, bug fix, feature, or refactoring. For mixed work, choose the dominant outcome and use other sections only where useful. No mandatory extra handoff, phase, checklist, test count, or status artifact. A simple task may use the applicable steps inline. When classification is uncertain, gather authorized evidence; do not expand approval.

The coordinating agent selects the route and communicates it in existing delegation context. The executing agent owns related investigation, design, implementation, and repair within its delegated grants. The independent reviewer challenges the outcome and evidence without editing, delegating, or posting. Read the relevant playbook rather than all references; summarize material evidence and decisions, not full transcripts.

## Engineering principles

- **Evidence first:** reproduce a defect on the affected surface when feasible; identify the mechanism before repairing. A workaround that hides an invalid state is not a root-cause fix.
- **Attack the premise:** if two fixes sharing an assumption fail the same gate, state that assumption and obtain evidence that distinguishes it from an alternative before another such fix.
- **Data shape first:** model the domain and its invariants before logic. Prefer clear types and boundaries, isolate shared mutable state, and avoid speculative abstraction.
- **Subtract before adding:** remove verified dead weight and avoid parallel legacy paths where compatibility is not required. Do not remove safety checks, public contracts, or authorized verification merely for simplicity.
- **Verifiable units:** use small meaningful steps with applicable checks; prefer one cohesive owner for coupled changes and parallelize independent scopes only.
- **Prove the outcome:** check the real behavior or artifact; a compile, a proxy or a worker claim is not by itself proof. Reuse the existing test-design and code-review Skills. Anchor evidence to the actual observed state and disclose gaps.
- **Encode recurring lessons structurally:** prefer justified tests, types or lint to repeated prompt text; do not make a new rule or source edit outside delegated authority.

Use the existing task and result formats. Do not invent new approval gates, fixed retry budgets, subagents, tool names, external plugins, automatic commits or remote actions.
