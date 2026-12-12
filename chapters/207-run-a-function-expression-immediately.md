| [Previous: Create a Bound Function with bind](206-create-a-bound-function-with-bind.md) | [Next: Keep Private State with Closures](208-keep-private-state-with-closures.md) |
| --- | ---: |

# 207 - Run a Function Expression Immediately

**Course section:** Advanced functions  
**Prerequisites:** Chapters 040 to 047 and 056.  
**Core idea:** An immediately invoked function expression, or IIFE, is created and called in the same expression.

## Basic IIFE

~~~js
(function () {
    const message = "This function runs now";
    console.log(message);
})();
~~~

Parentheses make the function an expression, and the final parentheses invoke it. An arrow form is also possible:

~~~js
(() => {
    console.log("One-time setup");
})();
~~~

## Pass values into an IIFE

~~~js
(function (appName) {
    console.log(`Starting ${appName}`);
}) ("Study Desk");
~~~

The argument is supplied immediately, like any ordinary function call.

## Scope and modern modules

Variables declared inside an IIFE stay inside its function scope:

~~~js
(function () {
    const temporaryCache = new Map();
    console.log(temporaryCache.size);
})();
~~~

IIFEs were commonly used to avoid global variables in older scripts. JavaScript modules already have their own scope, so new code usually does not need an IIFE just for isolation.

## Solved review

1. **What does IIFE stand for?** Immediately Invoked Function Expression.
2. **Why wrap the function in parentheses?** To make it an expression that can be called immediately.
3. **Is an IIFE needed for module-level variable privacy?** Usually not, because modules have their own scope.

## Solved exercise

Log a private counter value without creating a global variable:

~~~js
(function () {
    const counter = 1;
    console.log(counter);
})();
~~~

The code prints `1`; `counter` is not available outside the IIFE.

## Solved coding challenge

Create an IIFE that receives two scores and prints their total:

~~~js
(function (first, second) {
    console.log(first + second);
})(18, 24);
~~~

The result is `42`.


| [Previous: Create a Bound Function with bind](206-create-a-bound-function-with-bind.md) | [Next: Keep Private State with Closures](208-keep-private-state-with-closures.md) |
| --- | ---: |
## References

- [Immediately invoked function expressions](https://developer.mozilla.org/en-US/docs/Glossary/IIFE)
