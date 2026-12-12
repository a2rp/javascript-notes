# Chapter 114 - Throw and Catch Custom Errors

| Previous | Next |
| --- | --- |
| [Detect Silent JavaScript Errors](113-detect-silent-javascript-errors.md) | [Inspect JavaScript Error Objects](115-inspect-javascript-error-objects.md) |

The `try`, `catch`, `throw`, and `finally` statements let code detect, report, handle, and clean up after exceptional situations. Use them when an operation cannot continue normally.

## Throw an Error object

Use `throw` to signal that a function received data it cannot safely process. Prefer an `Error` object so the error has a name, a message, and a stack trace.

~~~js
function setRating(value) {
    if (!Number.isInteger(value) || value < 1 || value > 5) {
        throw new RangeError("Rating must be a whole number from 1 to 5.");
    }
    return value;
}
~~~

Throwing stops the current function until a matching catch handles the error or the error reaches the environment.

~~~js
try {
    console.log(setRating(8));
} catch (error) {
    console.log(`${error.name}: ${error.message}`);
}
~~~

Avoid throwing plain strings or numbers. They lack the standard Error properties and make handling less consistent.

## Handle only what you can recover from

~~~js
function loadPreferences(text) {
    try {
        return JSON.parse(text);
    } catch (error) {
        if (error instanceof SyntaxError) {
            return { theme: "light" };
        }
        throw error;
    }
}
~~~

The example handles invalid JSON with a safe default and rethrows unexpected errors. Do not hide an error with an empty catch block.

## Finally for cleanup

~~~js
let loading = true;

try {
    // Perform an operation that may fail.
    throw new Error("Request failed");
} catch (error) {
    console.log(error.message);
} finally {
    loading = false;
}

console.log(loading); // false
~~~

`finally` runs after a normal result or an error. A `return` or `throw` inside `finally` can override an earlier return or error, so avoid using either there unless that behavior is intentional.

## Validate ordinary input without exceptions

Not every invalid value needs an exception. For expected user input, a result object can be simpler:

~~~js
function validateEmail(text) {
    if (!text.includes("@")) {
        return { valid: false, message: "Add an @ sign." };
    }
    return { valid: true, message: "Looks good." };
}
~~~

Use thrown errors for exceptional failures or broken assumptions. Use ordinary return values for expected validation outcomes.

## Exercises with answers

1. **Why is `throw new Error("message")` generally better than `throw "message"`?**

   An Error provides standard `name` and `message` properties and a stack trace.

2. **When does `finally` run?**

   After the `try` and optional `catch` path, whether the try block succeeds or throws.

3. **Why might a catch block rethrow an error?**

   To handle a known recoverable case while allowing unexpected errors to reach code that can handle them.

### Coding challenge with solution

Create `calculateShipping()` that throws a `RangeError` for a negative weight and otherwise returns a simple fee.

~~~js
function calculateShipping(weight) {
    if (!Number.isFinite(weight) || weight < 0) {
        throw new RangeError("Weight must be a non-negative number.");
    }
    return weight === 0 ? 0 : 5 + weight * 1.25;
}

try {
    console.log(calculateShipping(2)); // 7.5
    console.log(calculateShipping(-1));
} catch (error) {
    console.log(`${error.name}: ${error.message}`);
}
~~~

| Previous | Next |
| --- | --- |
| [Detect Silent JavaScript Errors](113-detect-silent-javascript-errors.md) | [Inspect JavaScript Error Objects](115-inspect-javascript-error-objects.md) |
## References

- [throw statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/throw)
