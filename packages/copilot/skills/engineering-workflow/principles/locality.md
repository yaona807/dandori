# Locality and proximity

Minimize the amount of code and state a reader must inspect or remember to understand a particular operation.

Apply when placing declarations, shared constants, helpers, related files, or mutable state.

- Declare values near their first meaningful use; limit scope to where the value is needed. Keep related behavior close enough to understand locally.
- Preserve lifetime, identity, evaluation order, and timing, including the moment at which mutable state is read. A snapshot taken before a callback may differ from a live read if the callback can reenter or mutate the state. Shared constants, invariants, resources, and long-lived state belong at the scope that owns them.
- Avoid unnecessary navigation and distant declarations. Do not split code merely because it is large; split when ownership, discoverability, or independent changes benefit.

## Counterexample: timing matters

```ts
// Capture the stack before entering the asynchronous callback.
const timeoutError = new TimeoutError();

setTimeout(() => {
  reject(timeoutError);
}, timeoutMs);
```

Keep the error creation and rationale where they are if the caller stack must be preserved. Moving creation into the callback changes the stack. Likewise, capture a start timestamp before the operation being measured, not just before returning it.

**Judgment:** Can the reader find where a value comes from, where it is used, and what can change it without unnecessary navigation or memory burden?
