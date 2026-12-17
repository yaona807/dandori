# Code quality principles

Excellent engineers solve sophisticated problems with simple code. Write code that a junior engineer familiar with the language can understand, safely modify, and verify.

Required behavior, correctness, and safety come first. Optimize the combined cost of understanding, changing, and verifying code. Apply the principles together; do not sacrifice one quality goal merely to conform to a particular technique.

Read this document in full when designing, implementing, modifying or evaluating source code. Apply the relevant principles together, including those that may reveal overlooked risks; choose the depth and methods of application autonomously. The complete criteria are here; no separate principle files are needed.

Examples illustrate judgment, not mandatory syntax, formatting, or decomposition. A principle may justify keeping code as it is. Judge the actual design or diff, not a claimed list of applied principles. Adapt them to the language, contracts, and codebase. Do not enforce arbitrary limits on lines, function or file size, name length, comment counts, or abstraction depth. Do not turn these principles into a mandatory checklist, additional review gate, or permission grant. Keep adequate code unchanged.

## Correctness

Preserve the meaning of the required behavior, not merely the apparent result of a common case.

Apply when changing conditions, value representations, evaluation order, concurrency, state transitions, interfaces, or refactoring existing behavior.

- Distinguish absence, empty values, valid falsy values, and failures when their meanings differ.
- Preserve short-circuit evaluation, receiver binding, side effects, timing, and required error behavior. Respect external contracts and necessary safety checks. Preserve required laziness, bounded consumption, and resource behavior; materializing an iterable can consume extra items or fail on an unbounded input.
- Before changing a contract, establish what is intentionally changing and what must remain compatible, including observable callback, error, and ordering behavior. Trace the value through relevant processing stages and callers. For parsers, check delimiters and escaping across all affected stages; do not assume a local fix resolves the whole input.
- Verify meaningful behavior, including boundary and interaction cases when they matter. A passing old suite is not evidence that a newly requested case works. Derive checks from the actual contract or specification, not just from the implementation; consider language-specific matching, ordering, and edge cases.
- Preserve the semantics of supplied mapping classes, callbacks, and extension points. A plain collection is not necessarily equivalent to a specialized collection with the same entries.

### Example

A patch treats only `undefined` as omitted; an empty name and a null bio are valid updates.

```ts
// Incorrect: discards valid updates.
const name = patch.name || profile.name;
const bio = patch.bio ?? profile.bio;
```

```ts
const name = patch.name === undefined ? profile.name : patch.name;
const bio = patch.bio === undefined ? profile.bio : patch.bio;
```

Do not replace `Object.is` with `===` or a receiver-sensitive function with an arrow merely to simplify appearance. Such changes can alter observable behavior.

**Judgment:** Does the change satisfy the required behavior for meaningful cases and preserve the contracts that must remain unchanged?

## Simplicity

Solve the actual problem with the simplest sufficient design. A junior engineer familiar with the language should be able to follow the solution.

Apply when choosing a design, syntax, standard method, control flow, or new mechanism.

- Express intent directly using idiomatic language features and standard methods. Prefer understandable operations composed into sophisticated behavior, not clever expressions or artificially basic syntax.
- Remove unnecessary branches, layers, and speculative machinery; reuse adequate existing mechanisms and existing representations of the same fact. Retain essential complexity and justified protections. Do not copy an existing pattern into a new context without checking whether its assumptions still hold.
- Prefer array methods such as `filter`, `map`, `find`, `some`, `every`, `reduce`, and `forEach` when they naturally express the operation. Use loops when they make control flow, ordering, or effects clearer.

### Example

```ts
const activeUserNames = users
  .filter(user => user.active)
  .map(user => user.name);
```

Do not replace this with a mutable accumulator just to use basic syntax. Conversely, a loop is natural for a parser that tracks quotes, escaping, and delimiter positions. Keep an adequate implementation even if another expression is shorter. For a configurable mapping merge, preserve the mapping's own update and deletion semantics instead of merging ordinary dictionaries and converting afterward. If an existing concurrency limit can express a paused state as zero under the required contract, do not introduce an independent pause flag and a second scheduler.

**Judgment:** Does each mechanism serve an actual requirement, and is the solution easier to understand without weakening behavior?

## Self-descriptiveness

Make the code communicate its own intent, so a reader need not decode expressions or rely on comments describing what happens.

Apply when naming values and operations, designing types and signatures, writing conditions, or adding explanatory comments.

- Name variables, constants, functions, and types by their role and domain meaning. Make the declaration or signature reveal the nature of the value, its shape where relevant, and the operation's intent. Avoid vague names and redundant type encoding.
- When an expression is not immediately meaningful, simplify it, improve names, or introduce an explanatory variable. Restructure when that is more helpful. Prefer a variable that names a real domain decision or a meaningful intermediate value; do not split a readable chain or extract every obvious expression just to introduce a name.
- Preserve meaningful rationale, external constraints, public contracts, and context that code cannot convey economically. A What comment is a signal to inspect clarity, not an instruction to delete it blindly.

### Example

```ts
// Calculate the total amount of paid orders.
const total = orders.filter(o => o.paid).reduce((a, o) => a + o.amount, 0);
```

```ts
const totalPaidAmount = orders
  .filter(order => order.paid)
  .reduce((total, order) => total + order.amount, 0);
```

The chain is already understandable; do not require an intermediate variable for `paidOrders`. Name a compound business decision when its meaning is not obvious:

```ts
const canEditOrder =
  order.ownerId === currentUser.id && order.status === 'draft';

if (!canEditOrder) {
  return;
}
```

If a concise condition already communicates intent, keep it. Do not move an effectful condition out of a short-circuited expression merely to name it. See [locality](#locality-and-proximity) for a comment whose rationale must survive.

**Judgment:** Can a reader understand what a declaration represents and why a branch exists without inspecting unrelated code or decoding a comment?

## Semantic grouping

Let readers understand code in meaningful blocks rather than deciphering each line independently.

Apply when arranging related statements, processing phases, declarations, and helper definitions.

- Keep operations serving the same immediate purpose together, including their local declarations where practical. Separate distinct phases with whitespace or existing structural conventions.
- Group helper definitions and execution flow separately when interleaving them would obscure the main path. Respect closure, initialization, and language-specific ordering constraints.
- Use grouping at the appropriate scale: statements, functions, components, or modules. A blank line can be enough; do not extract functions solely to create visual groups.

### Example

```ts
const orders = await fetchOrders(userId);
const paidOrders = orders.filter(order => order.paid);
const totalAmount = calculateTotalAmount(paidOrders);
const report = createReport(userId, totalAmount);
await saveReport(report);
return report;
```

```ts
const orders = await fetchOrders(userId);

const paidOrders = orders.filter(order => order.paid);
const totalAmount = calculateTotalAmount(paidOrders);

const report = createReport(userId, totalAmount);
await saveReport(report);

return report;
```

The phases are retrieval, calculation, persistence, and return. Avoid both a wall of unrelated statements and a blank line after every statement.

**Judgment:** Can a reader recognize the purpose and boundaries of the main phases at a glance?

## Locality and proximity

Minimize the amount of code and state a reader must inspect or remember to understand a particular operation.

Apply when placing declarations, shared constants, helpers, related files, or mutable state.

- Declare values near their first meaningful use; limit scope to where the value is needed. Keep related behavior close enough to understand locally.
- Preserve lifetime, identity, evaluation order, and timing, including the moment at which mutable state is read. A snapshot taken before a callback may differ from a live read if the callback can reenter or mutate the state. Shared constants, invariants, resources, and long-lived state belong at the scope that owns them.
- Avoid unnecessary navigation and distant declarations. Do not split code merely because it is large; split when ownership, discoverability, or independent changes benefit.

### Counterexample: timing matters

```ts
// Capture the stack before entering the asynchronous callback.
const timeoutError = new TimeoutError();

setTimeout(() => {
  reject(timeoutError);
}, timeoutMs);
```

Keep the error creation and rationale where they are if the caller stack must be preserved. Moving creation into the callback changes the stack. Likewise, capture a start timestamp before the operation being measured, not just before returning it.

**Judgment:** Can the reader find where a value comes from, where it is used, and what can change it without unnecessary navigation or memory burden?

## Responsibility

Give each function, class, component, or module a coherent responsibility. Place behavior with its natural owner.

Apply when assigning validation, business rules, state ownership, orchestration, persistence, or presentation to a unit.

- Let the parent coordinate the use case; let subordinate units own the details of their responsibilities. Avoid duplicating a child's rules in its callers or making a child decide unrelated parent policy.
- Keep operations that together realize one responsibility in the same unit when appropriate. One responsibility does not mean one statement or one operation.
- Make ownership and dependency direction explicit enough that a change to one concern does not require unrelated changes. Before adding a feature, identify the unit that already owns the relevant decision; do not create a competing owner when that unit can express the new requirement.

### Example

Assume validation and pricing are independently meaningful business rules, and the repository owns persistence.

```ts
async function registerOrder(input: OrderInput): Promise<Order> {
  validateOrder(input);
  const total = calculateOrderTotal(input.items);

  const order = createOrder(input, total);
  await orderRepository.save(order);

  return order;
}
```

Keep the use-case sequence visible. Do not move pricing into persistence or create trivial wrappers around every step. A local validation check can stay in the parent when it belongs only to that use case.

**Judgment:** Is it clear which unit owns each decision and which unit coordinates the overall operation?

## Abstraction

Hide meaningful detail only when the abstraction reduces the overall cost of comprehension, change, or verification.

Apply when extracting functions, splitting files, introducing interfaces, or generalizing repeated code.

- Extract independently meaningful responsibilities, stable domain rules, or details a caller should not need to know. A single caller can justify extraction if the interface genuinely hides complexity.
- Balance the benefit against navigation, parameter passing, hidden dependencies, and conceptual overhead. Keep straightforward local code together when naming and grouping suffice.
- Consolidate duplicated decisions that represent the same rule; do not unify incidental similarity or predict hypothetical reuse. Give an extracted helper a contract no broader than its actual purpose; for a parser of a small set of single-character delimiters, a narrow delimiter type may communicate the contract better than an unrestricted string.

### Example

```ts
function multiply(price: number, quantity: number) {
  return price * quantity;
}
function calculateSubtotal(price: number, quantity: number) {
  return multiply(price, quantity);
}
```

```ts
function calculateSubtotal(price: number, quantity: number) {
  return price * quantity;
}
```

The forwarding helper hides no meaningful detail. In contrast, a one-caller `calculateDiscount` can be useful when it owns tiered pricing rules. Do not inline an existing boundary that provides a real contract or isolation.

**Judgment:** Can the caller ignore meaningful implementation details, and is that benefit greater than the added indirection?

## Predictability

Make an operation's behavior understandable from its interface, naming, and visible data flow.

Apply when designing signatures, composing operations, handling errors, or changing shared state and external systems.

- Use names, types, and parameters that communicate valid inputs and outcomes. Distinguish meaningful cases instead of hiding them behind positional flags or ambiguous results.
- Make mutation ownership, side effects, and error behavior apparent. Avoid silently swallowing unexpected errors or changing the meaning of a variable through unrelated assignments. Limit exception handling to the operation whose failure is intended to be handled; a caller-supplied conversion or callback may raise the same exception for a different reason. Do not make existing behavior more predictable by silently changing its contract; establish whether changing it is within the task.
- Make correct usage natural. Respect existing public interfaces and do not introduce wrappers or option objects solely for style.
- Match the effects of an operation to its contract. A cache lookup may refresh recency or invoke a missing-key hook; a read-only expiration query should not do either. Trace callbacks and normalization stages before sharing or reordering them.

### Example

When designing a new interface with independent boolean options:

```ts
fetchUsers(true, false, 100);
```

```ts
fetchUsers({ activeOnly: true, includeDeleted: false, limit: 100 });
```

The second interface exposes the meaning at the call site. A familiar call such as `slice(0, 10)` needs no options object. Do not change an established API merely to mimic the example.

### Counterexample: live state versus snapshot

```ts
const previousState = state;
state = nextState;
listeners.forEach(listener => listener(state, previousState));
```

If listeners can synchronously update `state`, replacing the live read inside the callback with a captured `nextState` can change what later listeners observe. Preserve the existing contract in a refactor; do not assume an immutable-looking snapshot is equivalent.

**Judgment:** Can callers predict what happens, how to use the operation correctly, and what can fail or change without reading its implementation?

## Minimal state

Keep only the state required to represent the system. Avoid independent mutable copies of the same fact.

Apply when introducing stored values, derived state, flags, caches, or synchronization.

- Keep one authoritative representation of a fact within the relevant ownership boundary. Derive values when practical rather than updating duplicate facts independently.
- Prefer immutable values or explicit transitions where they clarify data flow. Limit mutable state to its necessary scope and owner.
- Use types and data structures that represent the actual domain and avoid contradictory states when useful. Retain distinct state when it represents distinct facts or history. Normalize values to the representation a state variable actually claims to hold: a pending-promise slot should contain a promise or an explicit absence, not arbitrary callback results.
- Cache or materialize derived values when justified by performance or system constraints; define the consistency and invalidation contract.

### Example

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

## Maintainability

Make the code safe and economical to change and verify over time.

Apply when changing existing code, choosing module boundaries, or deciding whether a refactor is worth doing.

- Inspect relevant existing patterns, callers, and tests. Respect established conventions and compatible interfaces unless a justified change requires otherwise. When intentionally changing a public contract, check affected declarations, documentation, examples, and callers; keep unrelated contracts unchanged.
- Keep related responsibilities cohesive and unrelated concerns loosely coupled. Localize the consequences of expected changes and avoid duplicating the same business decision.
- Verify the relevant behavior with proportionate evidence. Use existing checks plus focused cases for the requested change or credible interactions. Do not treat passing tests as proof of readability, or add test-only production complexity merely to satisfy a test pattern.
- Change only what materially helps the requested outcome within scope. Weigh improvement against change cost, new complexity, and regression risk; retain adequate code. When an experiment shows that a proposed cleanup changes the contract without a compensating benefit, revert it instead of adding repairs to justify the cleanup.

### No-change example

```ts
const totalAmount = orders.reduce(
  (total, order) => total + order.amount,
  0
);
```

If this already fits the project and its contract, leave it unchanged. Neither extracting a helper nor replacing `reduce` with a loop is a meaningful improvement by itself. A material duplicated pricing rule, on the other hand, may justify centralization.

**Judgment:** Can a maintainer make and verify a relevant change with limited unrelated work? Is the proposed improvement worth its cost and risk?
