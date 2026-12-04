# Responsibility

Give each function, class, component, or module a coherent responsibility. Place behavior with its natural owner.

Apply when assigning validation, business rules, state ownership, orchestration, persistence, or presentation to a unit.

- Let the parent coordinate the use case; let subordinate units own the details of their responsibilities. Avoid duplicating a child's rules in its callers or making a child decide unrelated parent policy.
- Keep operations that together realize one responsibility in the same unit when appropriate. One responsibility does not mean one statement or one operation.
- Make ownership and dependency direction explicit enough that a change to one concern does not require unrelated changes. Before adding a feature, identify the unit that already owns the relevant decision; do not create a competing owner when that unit can express the new requirement.

## Example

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
