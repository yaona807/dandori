# Simplicity

Solve the actual problem with the simplest sufficient design. A junior engineer familiar with the language should be able to follow the solution.

Apply when choosing a design, syntax, standard method, control flow, or new mechanism.

- Express intent directly using idiomatic language features and standard methods. Prefer understandable operations composed into sophisticated behavior, not clever expressions or artificially basic syntax.
- Remove unnecessary branches, layers, and speculative machinery; reuse adequate existing mechanisms and existing representations of the same fact. Retain essential complexity and justified protections. Do not copy an existing pattern into a new context without checking whether its assumptions still hold.
- Prefer array methods such as `filter`, `map`, `find`, `some`, `every`, `reduce`, and `forEach` when they naturally express the operation. Use loops when they make control flow, ordering, or effects clearer.

## Example

```ts
const activeUserNames = users
  .filter(user => user.active)
  .map(user => user.name);
```

Do not replace this with a mutable accumulator just to use basic syntax. Conversely, a loop is natural for a parser that tracks quotes, escaping, and delimiter positions. Keep an adequate implementation even if another expression is shorter. For a configurable mapping merge, preserve the mapping's own update and deletion semantics instead of merging ordinary dictionaries and converting afterward. If an existing concurrency limit can express a paused state as zero under the required contract, do not introduce an independent pause flag and a second scheduler.

**Judgment:** Does each mechanism serve an actual requirement, and is the solution easier to understand without weakening behavior?
