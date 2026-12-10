# Maintainability

Make the code safe and economical to change and verify over time.

Apply when changing existing code, choosing module boundaries, or deciding whether a refactor is worth doing.

- Inspect relevant existing patterns, callers, and tests. Respect established conventions and compatible interfaces unless a justified change requires otherwise. When intentionally changing a public contract, check affected declarations, documentation, examples, and callers; keep unrelated contracts unchanged.
- Keep related responsibilities cohesive and unrelated concerns loosely coupled. Localize the consequences of expected changes and avoid duplicating the same business decision.
- Verify the relevant behavior with proportionate evidence. Use existing checks plus focused cases for the requested change or credible interactions. Do not treat passing tests as proof of readability, or add test-only production complexity merely to satisfy a test pattern.
- Change only what materially helps the requested outcome within scope. Weigh improvement against change cost, new complexity, and regression risk; retain adequate code. When an experiment shows that a proposed cleanup changes the contract without a compensating benefit, revert it instead of adding repairs to justify the cleanup.

## No-change example

```ts
const totalAmount = orders.reduce(
  (total, order) => total + order.amount,
  0
);
```

If this already fits the project and its contract, leave it unchanged. Neither extracting a helper nor replacing `reduce` with a loop is a meaningful improvement by itself. A material duplicated pricing rule, on the other hand, may justify centralization.

**Judgment:** Can a maintainer make and verify a relevant change with limited unrelated work? Is the proposed improvement worth its cost and risk?
