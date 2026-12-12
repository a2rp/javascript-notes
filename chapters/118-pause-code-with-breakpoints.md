# Chapter 118 - Pause Code with Breakpoints

| Previous | Next |
| --- | --- |
| [Use the Browser Console to Debug](117-use-the-browser-console-to-debug.md) | [Read Common JavaScript Error Messages](119-read-common-javascript-error-messages.md) |

A breakpoint pauses a running program at a chosen line. While execution is paused, you can inspect values and see which statements run next.

## Set a breakpoint in developer tools

Open the browser developer tools and choose Sources or Debugger. Find the script, then click beside a line number to set a breakpoint. Trigger the page behavior that runs that code. When execution stops, inspect local variables and the call stack.

~~~js
function getSubtotal(price, quantity) {
    const subtotal = price * quantity;
    const tax = subtotal * 0.1;
    return subtotal + tax;
}

console.log(getSubtotal(20, 3));
~~~

Pause on the `tax` line to confirm the values of `price`, `quantity`, and `subtotal`.

## Step through the code

- **Step over** runs the current line without entering a called function.
- **Step into** enters a function call on the current line.
- **Step out** finishes the current function and returns to its caller.
- **Resume** continues until the next breakpoint or until the program finishes.

Use the Scope panel to see variables available at the paused line. The Watch panel can track an expression while you step through changing values.

## Use the debugger statement

The `debugger` statement pauses execution when developer tools are open and debugging is available.

~~~js
function findTotal(values) {
    const total = values.reduce((sum, value) => sum + value, 0);
    debugger;
    return total;
}

console.log(findTotal([4, 6, 10]));
~~~

Remove `debugger` statements before publishing. When no debugger is attached, they normally have no effect, but they are still leftover development code.

## Conditional breakpoints

Developer tools can often pause only when a condition is true. For a loop, a condition such as `index === 20` can avoid stopping on every iteration. The exact interface varies by browser.

## Exercises with answers

1. **Which control runs a line without entering a function called on that line?**

   Step over.

2. **What does the Scope panel show?**

   Variables that are available at the current execution point.

3. **What happens to a `debugger` statement when no debugger is attached?**

   It normally has no effect, though it should still be removed from production code.

### Coding challenge with solution

Use a temporary breakpoint to inspect the running total, and complete a function that sums only positive numbers.

~~~js
function sumPositive(values) {
    let total = 0;

    for (const value of values) {
        if (value > 0) total += value;
        // Set a browser breakpoint here to inspect value and total.
    }

    return total;
}

console.log(sumPositive([5, -2, 8])); // 13
~~~

| Previous | Next |
| --- | --- |
| [Use the Browser Console to Debug](117-use-the-browser-console-to-debug.md) | [Read Common JavaScript Error Messages](119-read-common-javascript-error-messages.md) |
## References

- [Sources panel: Debug JavaScript](https://developer.chrome.com/docs/devtools/javascript/breakpoints/)
