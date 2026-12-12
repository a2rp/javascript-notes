# Chapter 115 - Inspect JavaScript Error Objects

| Previous | Next |
| --- | --- |
| [Throw and Catch Custom Errors](114-throw-and-catch-custom-errors.md) | [Find Bugs with JavaScript Debugging](116-find-bugs-with-javascript-debugging.md) |

JavaScript errors are objects that describe a failure. The built-in `Error` type and its subclasses give code a consistent way to report and inspect problems.

## Create and inspect an error

~~~js
const error = new Error("The profile could not be loaded.");

console.log(error.name); // "Error"
console.log(error.message); // "The profile could not be loaded."
~~~

The `name` identifies the kind of error. The `message` explains it. Many environments also provide `stack`, which helps developers locate where an error was created. Stack formatting differs between environments.

## Built-in error subclasses

- `TypeError` means an operation used a value in an invalid way.
- `RangeError` means a value was outside an accepted range.
- `ReferenceError` means code tried to access an unavailable binding.
- `SyntaxError` means source text could not be parsed.
- `URIError` means a URI operation could not process its input.
- `AggregateError` groups multiple errors into one error object.

~~~js
try {
    decodeURIComponent("%E0%A4%A");
} catch (error) {
    console.log(error instanceof URIError);
    console.log(error.name, error.message);
}
~~~

## Preserve the original cause

When translating a lower-level error into a message for another layer, pass the original error as `cause`.

~~~js
function readConfiguration(text) {
    try {
        return JSON.parse(text);
    } catch (cause) {
        throw new Error("Configuration could not be read.", { cause });
    }
}

try {
    readConfiguration("{");
} catch (error) {
    console.log(error.message);
    console.log(error.cause?.name); // "SyntaxError"
}
~~~

The cause lets developers inspect the original failure without exposing its details directly to a user.

## Create a domain-specific error

~~~js
class MissingRecordError extends Error {
    constructor(recordId) {
        super(`No record exists with id ${recordId}.`);
        this.name = "MissingRecordError";
        this.recordId = recordId;
    }
}

const error = new MissingRecordError("R-18");
console.log(error instanceof Error); // true
console.log(error.name); // "MissingRecordError"
~~~

Use a custom subclass when callers need to distinguish one expected failure from another. Otherwise, a standard Error subclass is usually enough.

## Group multiple failures

~~~js
const errors = [new Error("Image failed"), new Error("Audio failed")];
const combined = new AggregateError(errors, "Two files could not load.");
console.log(combined.errors.length); // 2
~~~

## Exercises with answers

1. **Which property contains the human-readable error description?**

   `message`.

2. **How can a wrapper error keep the underlying error?**

   Pass it using the `cause` option when constructing the new Error.

3. **When is a custom error subclass useful?**

   When calling code needs to recognize and handle a specific domain failure.

### Coding challenge with solution

Create a `PaymentDeclinedError` subclass with a `code` property and catch it by its class.

~~~js
class PaymentDeclinedError extends Error {
    constructor(code) {
        super("The payment was declined.");
        this.name = "PaymentDeclinedError";
        this.code = code;
    }
}

try {
    throw new PaymentDeclinedError("LIMIT_REACHED");
} catch (error) {
    if (error instanceof PaymentDeclinedError) {
        console.log(error.name, error.code);
    } else {
        throw error;
    }
}
~~~

| Previous | Next |
| --- | --- |
| [Throw and Catch Custom Errors](114-throw-and-catch-custom-errors.md) | [Find Bugs with JavaScript Debugging](116-find-bugs-with-javascript-debugging.md) |
## References

- [Error objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
