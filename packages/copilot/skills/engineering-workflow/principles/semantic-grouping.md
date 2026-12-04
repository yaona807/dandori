# Semantic grouping

Let readers understand code in meaningful blocks rather than deciphering each line independently.

Apply when arranging related statements, processing phases, declarations, and helper definitions.

- Keep operations serving the same immediate purpose together, including their local declarations where practical. Separate distinct phases with whitespace or existing structural conventions.
- Group helper definitions and execution flow separately when interleaving them would obscure the main path. Respect closure, initialization, and language-specific ordering constraints.
- Use grouping at the appropriate scale: statements, functions, components, or modules. A blank line can be enough; do not extract functions solely to create visual groups.

## Example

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
