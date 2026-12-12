# Chapter 119 - Read Common JavaScript Error Messages

| Previous | Next |
| --- | --- |
| [Pause Code with Breakpoints](118-pause-code-with-breakpoints.md) | [Debug Asynchronous JavaScript](120-debug-asynchronous-javascript.md) |

An error message is a clue. It usually names the error category, describes what failed, and points to a file and line. Read the message before changing code, then inspect the referenced line and the values used there.

## ReferenceError: a name cannot be found

~~~js
const userName = "Asha";
console.log(username); // ReferenceError: username is not defined
~~~

The declared name uses a capital `N`, but the read uses a lowercase `n`. JavaScript names are case-sensitive. Check spelling, scope, and whether a declaration runs before use.

## TypeError: an operation does not fit a value

~~~js
let profile;
console.log(profile.name); // TypeError: cannot read name of undefined
~~~

Check why `profile` is missing. Optional chaining can be appropriate when an absent profile is an expected state:

~~~js
console.log(profile?.name); // undefined
~~~

Do not use optional chaining to conceal a value that should always exist.

## SyntaxError: source code cannot be parsed

~~~js
// Missing closing parenthesis:
// console.log("Ready";

console.log("Ready");
~~~

Check the reported line and also the lines immediately before it. An unclosed string, bracket, or brace can make the parser point later than the original mistake.

## RangeError: a value is outside an accepted range

~~~js
try {
    const list = new Array(-2);
} catch (error) {
    console.log(error.name); // RangeError
}
~~~

Validate values before passing them to an API with a restricted range.

## Errors versus incorrect results

Not all bugs produce an error message. `Number("abc")` returns `NaN`; `"4" + 2` returns a string. If the program runs but gives a wrong result, log the inputs and intermediate values, then check their types.

## A practical reading routine

1. Read the error type and message.
2. Open the linked file and line.
3. Inspect the value or name mentioned in the message.
4. Check the nearby code and the call that supplied the value.
5. Fix one cause and repeat the same action that produced the error.

## Exercises with answers

1. **What should you inspect for `ReferenceError: total is not defined`?**

   Check for a misspelling, missing declaration, or use outside the variable's scope.

2. **What is a likely cause of a TypeError while reading `.length`?**

   The value may be `null` or `undefined`, or it may not support that operation.

3. **Can an incorrect result occur without any thrown error?**

   Yes. Coercion and values such as `NaN` can make code continue with an unintended result.

### Coding challenge with solution

Correct this function so a missing name produces a readable fallback and a numeric quantity produces the right total.

~~~js
function describeOrder(order) {
    const name = order.customer?.name ?? "Guest";
    const quantity = Number(order.quantity);
    const price = Number(order.price);

    if (!Number.isFinite(quantity) || !Number.isFinite(price)) {
        return "Order contains an invalid number.";
    }

    return `${name}: ${quantity * price}`;
}

console.log(describeOrder({ quantity: "3", price: "4" })); // Guest: 12
~~~

| Previous | Next |
| --- | --- |
| [Pause Code with Breakpoints](118-pause-code-with-breakpoints.md) | [Debug Asynchronous JavaScript](120-debug-asynchronous-javascript.md) |
## References

- [JavaScript error reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors)
