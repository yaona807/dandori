# Predictability

Make an operation's behavior understandable from its interface, naming, and visible data flow.

Apply when designing signatures, composing operations, handling errors, or changing shared state and external systems.

- Use names, types, and parameters that communicate valid inputs and outcomes. Distinguish meaningful cases instead of hiding them behind positional flags or ambiguous results.
- Make mutation ownership, side effects, and error behavior apparent. Avoid silently swallowing unexpected errors or changing the meaning of a variable through unrelated assignments. Limit exception handling to the operation whose failure is intended to be handled; a caller-supplied conversion or callback may raise the same exception for a different reason. Do not make existing behavior more predictable by silently changing its contract; establish whether changing it is within the task.
- Make correct usage natural. Respect existing public interfaces and do not introduce wrappers or option objects solely for style.
- Match the effects of an operation to its contract. A cache lookup may refresh recency or invoke a missing-key hook; a read-only expiration query should not do either. Trace callbacks and normalization stages before sharing or reordering them.

## Example

When designing a new interface with independent boolean options:

```ts
fetchUsers(true, false, 100);
```

```ts
fetchUsers({ activeOnly: true, includeDeleted: false, limit: 100 });
```

The second interface exposes the meaning at the call site. A familiar call such as `slice(0, 10)` needs no options object. Do not change an established API merely to mimic the example.

## Counterexample: live state versus snapshot

```ts
const previousState = state;
state = nextState;
listeners.forEach(listener => listener(state, previousState));
```

If listeners can synchronously update `state`, replacing the live read inside the callback with a captured `nextState` can change what later listeners observe. Preserve the existing contract in a refactor; do not assume an immutable-looking snapshot is equivalent.

**Judgment:** Can callers predict what happens, how to use the operation correctly, and what can fail or change without reading its implementation?
