# Chapter 112 - Handle Runtime Errors with try and catch

| Previous | Next |
| --- | --- |
| [Unpack Values with Destructuring](111-unpack-values-with-destructuring.md) | [Notice Silent JavaScript Errors](113-notice-silent-javascript-errors.md) |

An error is a problem that prevents code from completing as intended. Some errors come from invalid code, while others happen at runtime because a value or input is unexpected. JavaScript provides `try` and `catch` for handling runtime errors that a program can recover from.

## Catch a runtime error

Place code that may fail inside `try`. If it throws an error, execution moves to `catch`.

~~~js
try {
    const value = JSON.parse("{bad json}");
    console.log(value);
} catch (error) {
    console.log("The text could not be read as JSON.");
}
~~~

After the catch block, the program can continue:

~~~js
try {
    decodeURI("%%% ");
} catch (error) {
    console.log(error.name); // URIError
}

console.log("The rest of the program can run.");
~~~

Keep the `try` block focused. Catching an error too broadly can hide bugs that should be fixed instead of ignored.

## Common built-in error types

- `ReferenceError` occurs when code accesses an unavailable variable.
- `TypeError` occurs when an operation is not valid for a value, such as calling a number like a function.
- `RangeError` occurs when a value is outside an allowed range.
- `URIError` can occur when a URI function receives malformed encoded text.
- `SyntaxError` occurs when source text does not follow JavaScript grammar. A syntax error in a script prevents that script from running, so a `try` block in that same invalid script cannot catch it.

~~~js
try {
    const items = new Array(-1);
} catch (error) {
    console.log(error.name); // RangeError
}
~~~

`EvalError` remains part of the language's built-in error names, but modern JavaScript does not normally create it. Errors caused by `eval()` are generally another error type, such as `SyntaxError`.

## Read error details

An error object commonly provides a `name` and a `message`.

~~~js
try {
    JSON.parse("{title: 'Note'}");
} catch (error) {
    console.log(error.name);
    console.log(error.message);
}
~~~

Show a clear, appropriate message to users. During development, inspect the error details in the console so the cause is not lost.

## Recover with a fallback

~~~js
function readSettings(text) {
    try {
        return JSON.parse(text);
    } catch (error) {
        return { theme: "light" };
    }
}

console.log(readSettings('{"theme":"dark"}'));
console.log(readSettings("not JSON"));
~~~

Use a fallback only when it is safe for the application. If invalid data must be corrected by a person, return an error result instead of silently replacing it.

## `finally` runs after either path

An optional `finally` block runs after `try` and `catch`, whether an error occurred or not. It is useful for cleanup.

~~~js
try {
    console.log("Working...");
} catch (error) {
    console.log("Something failed.");
} finally {
    console.log("Finished.");
}
~~~

## Exercises with answers

1. **Where does execution continue when a statement in `try` throws?**

   It continues in the matching `catch` block.

2. **Can `try...catch` in a script handle a syntax error that prevents the script from parsing?**

   No. The script cannot begin executing its `try` block when its source has invalid syntax.

3. **Which error type can result from creating an array with a negative length?**

   `RangeError`.

4. **What is a useful purpose for `finally`?**

   Running cleanup code whether the operation succeeded or failed.

### Coding challenge with solution

Write `parseProfile()` to read JSON text. Return the profile when it is valid. For invalid JSON, return an object containing a helpful error message.

~~~js
function parseProfile(text) {
    try {
        const profile = JSON.parse(text);

        if (typeof profile.name !== "string" || profile.name.trim() === "") {
            return { error: "A profile name is required." };
        }

        return { profile };
    } catch (error) {
        return { error: "Profile data must be valid JSON." };
    }
}

console.log(parseProfile('{"name":"Ari"}'));
console.log(parseProfile("{name: Ari}"));
~~~

The first call returns the profile. The second returns a readable error result instead of stopping the program.

| Previous | Next |
| --- | --- |
| [Unpack Values with Destructuring](111-unpack-values-with-destructuring.md) | [Notice Silent JavaScript Errors](113-notice-silent-javascript-errors.md) |
## References

- [try...catch statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)
