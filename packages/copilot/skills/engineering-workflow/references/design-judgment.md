# Design judgment

Use this reference for consequential architecture, state, interface or cross-boundary decisions when the main Skill and existing [code quality principles](../principles/README.md) are insufficient. These examples supplement those principles, not a new checklist, authority or required design document. Preserve human agreement and approved execution boundaries.

## Model the problem, not a pattern

Identify the concepts and business rules that the software must represent. Separate an externally observable contract from a current implementation detail. For example, a reservation that can be pending, confirmed or cancelled may need distinct valid transitions and ownership of capacity; a generic set of boolean flags can admit contradictory states. Prefer a representation that prevents those invalid states. A simple display toggle does not need a domain model or state machine.

## Ownership, boundaries and failure

Locate the natural owner of each invariant and decide how other units request changes. For example, updating an order and decrementing shared stock must preserve the stock invariant under concurrent requests and failures; moving both writes into independent services without a justified consistency strategy can create an invalid intermediate state. Keep the invariant inside an existing transactional boundary when sufficient. Do not add coordination if independent writes or ordinary recovery are enough.

Make dependencies reflect actual change coupling: if multiple callers must know a component's internal representation, expose a coherent contract at its natural boundary. Do not add interfaces, layers or dependency inversion merely because a pattern recommends them. Compare how likely changes affect callers, testing, deployment and recovery.

## Compatibility and reversibility

For changes to persisted state, public APIs or failure semantics, consider existing clients, partial deployment, rollback and migration. For example, adding a compatible field can avoid forcing simultaneous client upgrades; removing an old field may require an agreed transition and evidence that dependent callers are migrated. For a local implementation change with no meaningful contract impact, a formal migration plan is unnecessary.

## Compare the meaningful alternatives

Compare feasible approaches against actual requirements, invariants, operational cost, maintainability and failure behavior. Reuse an existing mechanism when it meets those needs. A new cache service might be justified by measured shared load or durability requirements, but not for a local repeated lookup that an existing mechanism handles safely. A small authorized experiment may resolve a material uncertainty; do not implement product changes before human design agreement.

Explain the recommended structure, behavior, material tradeoffs and unresolved assumptions concretely enough for the human to question and correct. After agreement, select detailed implementation autonomously. A material departure requires human agreement; design alone grants no action. Reviewer evaluates the actual proposed or implemented design independently against those same requirements and evidence rather than demanding a favorite architecture.
