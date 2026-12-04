# Abstraction

Hide meaningful detail only when the abstraction reduces the overall cost of comprehension, change, or verification.

Apply when extracting functions, splitting files, introducing interfaces, or generalizing repeated code.

- Extract independently meaningful responsibilities, stable domain rules, or details a caller should not need to know. A single caller can justify extraction if the interface genuinely hides complexity.
- Balance the benefit against navigation, parameter passing, hidden dependencies, and conceptual overhead. Keep straightforward local code together when naming and grouping suffice.
- Consolidate duplicated decisions that represent the same rule; do not unify incidental similarity or predict hypothetical reuse. Give an extracted helper a contract no broader than its actual purpose; for a parser of a small set of single-character delimiters, a narrow delimiter type may communicate the contract better than an unrestricted string.

## Example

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
