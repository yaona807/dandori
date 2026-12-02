# Outcome-specific playbooks

Methods adapted from Pstack poteto-mode. Apply proportionately under the existing grants; use only authorized tools and registered commands. These playbooks never require opening or merging a PR.

## Investigation
- Identify the concrete question, trace source, call sites, relevant history and available runtime evidence.
- Distinguish confirmed behavior, rationale, hypotheses and unknowns. Report source locations and alternatives where material.
- Read-only investigation stays read-only; a proposed change is not permission to implement it.

## Bug fix
- Capture the original failing behavior or a credible reproduction. If unavailable, disclose the gap; do not manufacture a passing reproduction.
- Form competing explanations and eliminate them with discriminating observations. Trace the first incorrect transition or decision. Inspect relevant regression history when available.
- When feasible and valuable, pin the failure with a behavior-level regression test before the fix. Repair the smallest root cause supported by evidence; check other occurrences of the same fault within scope.
- Verify the original scenario on the matching surface and relevant regression behavior. Record actual before/after evidence, gaps and remaining risk.

## Feature
- Establish the user-visible outcome, acceptance criteria, existing subsystem contracts and affected callers.
- Choose the domain model and boundaries before logic. Compare materially distinct alternatives if they matter; use an authorized small experiment when cheaper than guessing.
- Identify prerequisite steps and independent work; keep coupled changes with one owner, isolate concurrent writes, and avoid mandatory fan-out.
- Implement and verify meaningful increments. Migrate affected callers and document behavior when necessary. Report design tradeoffs and evidence against acceptance criteria.

## Refactoring
- Establish the behavior to preserve using existing reliable coverage or a proportionate characterization/baseline before changing structure. Do not silently add new behavior.
- Identify complexity to remove: invalid states, redundant branches, forwarding layers or unnecessary shared state. Prefer the smallest design that reduces reader load.
- Migrate internal callers and remove obsolete internal paths when compatible; keep required public interfaces and safety boundaries.
- Check behavior equivalence on the relevant surface and explain the simplification. Disclose unverified equivalence; do not treat compile/lint alone as a behavioral baseline.

## Independent review
Assess the chosen outcome: reproduction and root cause for a bug, acceptance and invariants for a feature, unchanged behavior and reduced complexity for a refactor, or accuracy and evidence for an investigation when review is necessary. Use the existing code-review Skill, prioritize material defects, and report actionable findings without changing the artifact. No routine review for a read-only answer is required.
