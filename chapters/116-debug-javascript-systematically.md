# Chapter 116 - Debug JavaScript Systematically

| Previous | Next |
| --- | --- |
| [Inspect JavaScript Error Objects](115-inspect-javascript-error-objects.md) | [Use the Browser Console to Debug](117-use-the-browser-console-to-debug.md) |

Debugging is the process of finding the cause of behavior that does not match what you expected. A simple routine is more reliable than guessing: reproduce the problem, inspect evidence, isolate the cause, change one thing, and test again.

## Reproduce and narrow the issue

Start with the smallest action that triggers the bug. Note what should happen and what actually happens. Check the most recent code path and the values it receives.

~~~js
function calculateTotal(price, quantity) {
    return price + quantity;
}

console.log(calculateTotal(12, 3)); // 15, but intended total is 36
~~~

The function runs without throwing. A focused test reveals the logic error: multiplication was intended.

~~~js
function calculateTotal(price, quantity) {
    return price * quantity;
}
~~~

## Inspect values and types

Do not assume that data has the type you expect, especially when it comes from a form, URL, or network response.

~~~js
const quantity = "3";
const price = 12;
console.log({ quantity, quantityType: typeof quantity, price });
~~~

Logging nearby values can show where the result first changes unexpectedly. Remove temporary logs when you finish, or replace useful diagnostic output with an intentional logging strategy.

## Read the full error message

An error usually includes a type, a message, and a location. Read the message from the beginning, inspect the named file and line, then look at nearby code. The first reported error can cause later errors, so fix problems from the top down.

Examples:

- `ReferenceError` often points to a misspelled or undeclared name.
- `TypeError` often means an operation does not fit the value, such as reading a property from `undefined`.
- A syntax error points to code the engine could not parse.

## Use browser developer tools

The Console displays errors and logged values. The Sources or Debugger panel lets you pause execution, inspect local variables, and move through code one statement at a time. The Network panel helps when data is loaded from a server.

~~~js
function applyTax(amount, rate) {
    const tax = amount * rate;
    const total = amount + tax;
    return total;
}
~~~

If the returned total is wrong, pause inside the function and inspect `amount`, `rate`, `tax`, and `total` as the function runs.

## Change one thing at a time

Make a small change that addresses the suspected cause. Run the same steps again. If the issue remains, undo or revise that change before trying another. This keeps evidence useful and reduces accidental new bugs.

## Exercises with answers

1. **A function returns an unexpected value but no error appears. What should you inspect first?**

   Inspect the input values, their types, and the intermediate result near the calculation.

2. **Why should you change one thing at a time while debugging?**

   It makes it easier to tell which change affected the behavior.

3. **Which browser tool helps examine a request that did not load?**

   The Network panel.

### Coding challenge with solution

Fix the total calculation and add a diagnostic log that shows its inputs and result.

~~~js
function calculateLineTotal(price, quantity) {
    const total = price * quantity;
    console.log({ price, quantity, total });
    return total;
}

console.log(calculateLineTotal(12, 3)); // 36
~~~

| Previous | Next |
| --- | --- |
| [Inspect JavaScript Error Objects](115-inspect-javascript-error-objects.md) | [Use the Browser Console to Debug](117-use-the-browser-console-to-debug.md) |
## References

- [JavaScript debugging](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Debugging_JavaScript)
