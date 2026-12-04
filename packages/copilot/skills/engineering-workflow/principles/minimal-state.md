# Minimal state

Keep only the state required to represent the system. Avoid independent mutable copies of the same fact.

Apply when introducing stored values, derived state, flags, caches, or synchronization.

- Keep one authoritative representation of a fact within the relevant ownership boundary. Derive values when practical rather than updating duplicate facts independently.
- Prefer immutable values or explicit transitions where they clarify data flow. Limit mutable state to its necessary scope and owner.
- Use types and data structures that represent the actual domain and avoid contradictory states when useful. Retain distinct state when it represents distinct facts or history. Normalize values to the representation a state variable actually claims to hold: a pending-promise slot should contain a promise or an explicit absence, not arbitrary callback results.
- Cache or materialize derived values when justified by performance or system constraints; define the consistency and invalidation contract.

## Example

```ts
type Cart = {
  items: CartItem[];
  itemCount: number;
  totalPrice: number;
};
```

If the totals always reflect current items, store only the items and derive:

```ts
const itemCount = items.reduce((count, item) => count + item.quantity, 0);
const totalPrice = items.reduce(
  (total, item) => total + item.unitPrice * item.quantity,
  0
);
```

A finalized order's charged price may be an independent historical fact, not a cache of current prices. Preserve it.

A one-shot listener may still appear in a previously captured dispatch snapshot after being removed from the registry. A per-subscription pending flag is justified when it prevents repeated invocation or honors cancellation of a captured callback; registration and invocation eligibility are distinct facts. Consume eligibility before calling user code.

**Judgment:** What facts must change together, and can unnecessary synchronization or contradictory states be eliminated?
