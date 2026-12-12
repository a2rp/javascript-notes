# Chapter 113 - Detect Silent JavaScript Errors

| Previous | Next |
| --- | --- |
| [Handle Runtime Errors with try and catch](112-handle-runtime-errors-with-try-and-catch.md) | [Throw and Catch Custom Errors](114-throw-and-catch-custom-errors.md) |

Not every bug throws an exception. A silent error is code that runs but produces an unexpected result. Because execution continues, these problems can be harder to notice than a visible crash.

## Results that look valid but are wrong

~~~js
console.log(1 / 0); // Infinity
console.log(Number("many")); // NaN

const account = {};
console.log(account.balance); // undefined
~~~

These operations do not throw. Add validation when a value must meet a rule before it is used.

~~~js
function getDiscountedPrice(price, discount) {
    if (!Number.isFinite(price) || !Number.isFinite(discount)) {
        throw new TypeError("Price and discount must be finite numbers.");
    }
    if (price < 0 || discount < 0 || discount > 1) {
        throw new RangeError("Price or discount is outside the allowed range.");
    }
    return price * (1 - discount);
}
~~~

## Assignment where comparison was intended

~~~js
let isReady = false;
if (isReady = true) {
    console.log("This branch runs because the assignment returns true.");
}
~~~

Use `===` to compare values and consider linting to catch accidental assignments in conditions.

~~~js
if (isReady === true) {
    console.log("Only runs when isReady is true.");
}
~~~

## Coercion can hide mistakes

~~~js
console.log("5" + 2); // "52"
console.log("5" - 2); // 3
console.log(5 == "5"); // true
~~~

Use explicit conversions and strict equality so the intended types are visible.

## Make invalid states visible

Use small checks near the source of the data. For numeric text, check for an empty field before converting, and then check the result with `Number.isFinite()` or `Number.isNaN()`.

~~~js
function parseCount(text) {
    if (text.trim() === "") return { error: "Count is required." };

    const count = Number(text);
    if (!Number.isInteger(count) || count < 0) {
        return { error: "Enter a non-negative whole number." };
    }

    return { value: count };
}
~~~

## Exercises with answers

1. **Does `Number("abc")` throw?**

   No. It returns `NaN`.

2. **Why is `if (active = true)` suspicious?**

   It assigns `true` to `active`, then tests the assigned value. A comparison should use `===`.

3. **What does reading a missing object property return?**

   It returns `undefined`.

### Coding challenge with solution

Write `parseAge()` that rejects empty, non-numeric, fractional, and negative input and returns a clear result for valid ages.

~~~js
function parseAge(text) {
    if (text.trim() === "") return { error: "Age is required." };

    const age = Number(text);
    if (!Number.isInteger(age) || age < 0) {
        return { error: "Age must be a non-negative whole number." };
    }

    return { value: age };
}

console.log(parseAge("24")); // { value: 24 }
console.log(parseAge("twenty")); // { error: ... }
~~~

| Previous | Next |
| --- | --- |
| [Handle Runtime Errors with try and catch](112-handle-runtime-errors-with-try-and-catch.md) | [Throw and Catch Custom Errors](114-throw-and-catch-custom-errors.md) |
## References

- [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
