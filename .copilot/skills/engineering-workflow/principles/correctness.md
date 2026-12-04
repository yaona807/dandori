# Correctness

Preserve the meaning of the required behavior, not merely the apparent result of a common case.

Apply when changing conditions, value representations, evaluation order, concurrency, state transitions, interfaces, or refactoring existing behavior.

- Distinguish absence, empty values, valid falsy values, and failures when their meanings differ.
- Preserve short-circuit evaluation, receiver binding, side effects, timing, and required error behavior. Respect external contracts and necessary safety checks. Preserve required laziness, bounded consumption, and resource behavior; materializing an iterable can consume extra items or fail on an unbounded input.
- Before changing a contract, establish what is intentionally changing and what must remain compatible, including observable callback, error, and ordering behavior. Trace the value through relevant processing stages and callers. For parsers, check delimiters and escaping across all affected stages; do not assume a local fix resolves the whole input.
- Verify meaningful behavior, including boundary and interaction cases when they matter. A passing old suite is not evidence that a newly requested case works. Derive checks from the actual contract or specification, not just from the implementation; consider language-specific matching, ordering, and edge cases.
- Preserve the semantics of supplied mapping classes, callbacks, and extension points. A plain collection is not necessarily equivalent to a specialized collection with the same entries.

## Example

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
