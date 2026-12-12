# Chapter 122 - Choose Clear JavaScript Naming Conventions

| Previous | Next |
| --- | --- |
| [Use an Asynchronous Debugging Checklist](121-use-an-asynchronous-debugging-checklist.md) | [Write Maintainable JavaScript](123-write-maintainable-javascript.md) |

Consistent style makes code easier to read, review, and change. Teams may choose different details, but every project benefits from shared conventions.

## Name values by their purpose

Use descriptive camelCase names for variables and functions. Use names that reveal what a value represents.

~~~js
const itemCount = 4;
function calculateSubtotal(unitPrice, quantity) {
    return unitPrice * quantity;
}
~~~

Avoid unclear names such as `x`, `temp`, or `data` when a more specific name is easy to use. Short names can be fine for tiny scopes, such as `i` in a short loop.

## Choose a consistent style

Use `const` by default and `let` when a binding needs reassignment. Prefer single responsibility functions and consistent spacing, quotes, and semicolons according to the project's conventions.

~~~js
const products = ["Cup", "Plate", "Spoon"];

for (const product of products) {
    console.log(product);
}
~~~

## Keep formatting readable

Break long expressions into clear steps. Use braces for control flow so the boundaries are visible.

~~~js
if (isAvailable) {
    reserveItem(itemId);
} else {
    showUnavailableMessage();
}
~~~

## Use comments for context

Comments should explain a reason or a constraint, not repeat what the code already says.

~~~js
// Keep one spare seat for accessibility requests.
const seatsToRelease = totalSeats - 1;
~~~

If a comment becomes inaccurate when code changes, it creates confusion. Keep comments short and maintain them with the code.

## Exercises with answers

1. **Which name is clearer for a function that converts cents to dollars: `convert()` or `centsToDollars()`?**

   `centsToDollars()` because it communicates the input and result.

2. **When should you use `let` instead of `const`?**

   When the variable binding must be reassigned.

3. **What should a useful comment explain?**

   Context, intent, or a constraint that is not obvious from the code.

### Coding challenge with solution

Rewrite unclear names into descriptive names and calculate a readable invoice total.

~~~js
const unitPrice = 7;
const itemQuantity = 3;
const taxRate = 0.08;

function calculateInvoiceTotal(price, quantity, tax) {
    const subtotal = price * quantity;
    return subtotal + subtotal * tax;
}

console.log(calculateInvoiceTotal(unitPrice, itemQuantity, taxRate)); // 22.68
~~~

| Previous | Next |
| --- | --- |
| [Use an Asynchronous Debugging Checklist](121-use-an-asynchronous-debugging-checklist.md) | [Write Maintainable JavaScript](123-write-maintainable-javascript.md) |
## References

- [JavaScript naming conventions](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Code_style_guide/JavaScript)
