| [Previous: Review the Temporal API](199-review-the-temporal-api.md) | [Next: Define Functions for Clear Reuse](201-define-functions-for-clear-reuse.md) |
| --- | ---: |

# 200 - Choose the Right Function Form

**Course section:** Advanced functions  
**Prerequisites:** Chapters 040 to 048. You should know declarations, expressions, parameters, return values, arrow functions, and callbacks.  
**Core idea:** JavaScript functions can be declared, stored, passed around, and returned. Choose a form that makes its behavior clear.

## Functions are values

A function can be stored in a variable, placed in an object, or passed to another function just like other values:

~~~js
function formatLabel(value) {
    return `[${value}]`;
}

const formatter = formatLabel;
console.log(formatter("ready"));
~~~

The variable holds the same function. Parentheses invoke it; without parentheses, the function itself is the value.

## Choose a function form

~~~js
function declaredTask() {
    return "named reusable task";
}

const expressionTask = function () {
    return "stored task";
};

const shortTask = () => "short expression";
~~~

Declarations are useful for named operations. Expressions are useful when a function is a value. Arrow functions are concise and inherit `this` from their surrounding scope, so they are not interchangeable with every regular function.

## Functions can receive functions

~~~js
function applyToScore(score, transform) {
    return transform(score);
}

const doubled = applyToScore(7, (value) => value * 2);
console.log(doubled);
~~~

The `transform` parameter is a callback. Passing a function lets a caller customize one part of an operation.

## Return a function

~~~js
function makePrefix(prefix) {
    return (word) => `${prefix}: ${word}`;
}

const announce = makePrefix("Update");
console.log(announce("Complete"));
~~~

The returned function remembers `prefix`. This behavior is called a closure and is explored later.

## Common mistakes

- Passing `saveItem()` calls it now. Passing `saveItem` gives another function the function value.
- Arrow functions do not create their own `this` or `arguments`.
- A function expression assigned to a `const` cannot be called before the assignment runs.
- Keep a function focused on one understandable task.

## Solved review

1. **Can a function be stored in an object?** Yes. It becomes a method when used as an object property.
2. **What does `run` pass?** The function value. `run()` passes the result of calling it.
3. **When is an arrow function unsuitable?** When the function needs its own dynamic `this`, such as a method designed to use its receiver.

## Solved exercise

Create a function that receives a number and a callback, then returns the callback result:

~~~js
function transformNumber(number, callback) {
    return callback(number);
}

console.log(transformNumber(5, (value) => value ** 2));
~~~

The output is `25`.

## Solved coding challenge

Build a reusable message creator that accepts a status and returns a function which prefixes any detail with that status:

~~~js
function createStatusMessage(status) {
    return (detail) => `${status} - ${detail}`;
}

const reportReady = createStatusMessage("Ready");
console.log(reportReady("All checks passed"));
~~~

The result is `Ready - All checks passed`.


| [Previous: Review the Temporal API](199-review-the-temporal-api.md) | [Next: Define Functions for Clear Reuse](201-define-functions-for-clear-reuse.md) |
| --- | ---: |
## References

- [Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
