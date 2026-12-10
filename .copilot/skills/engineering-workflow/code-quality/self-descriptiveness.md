# Self-descriptiveness

Make the code communicate its own intent, so a reader need not decode expressions or rely on comments describing what happens.

Apply when naming values and operations, designing types and signatures, writing conditions, or adding explanatory comments.

- Name variables, constants, functions, and types by their role and domain meaning. Make the declaration or signature reveal the nature of the value, its shape where relevant, and the operation's intent. Avoid vague names and redundant type encoding.
- When an expression is not immediately meaningful, simplify it, improve names, or introduce an explanatory variable. Restructure when that is more helpful. Prefer a variable that names a real domain decision or a meaningful intermediate value; do not split a readable chain or extract every obvious expression just to introduce a name.
- Preserve meaningful rationale, external constraints, public contracts, and context that code cannot convey economically. A What comment is a signal to inspect clarity, not an instruction to delete it blindly.

## Example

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

If a concise condition already communicates intent, keep it. Do not move an effectful condition out of a short-circuited expression merely to name it. See [locality](locality.md) for a comment whose rationale must survive.

**Judgment:** Can a reader understand what a declaration represents and why a branch exists without inspecting unrelated code or decoding a comment?
