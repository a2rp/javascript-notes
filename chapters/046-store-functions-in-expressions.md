| [Previous: Understand JavaScript Function Arguments](045-understand-javascript-function-arguments.md) | [Next: Write JavaScript Arrow Functions](047-write-javascript-arrow-functions.md) |
| --- | ---: |

# 046 - Store Functions in Expressions

**Course section:** JavaScript functions  
**Prerequisites:** Chapters 001 to 045. You should know declarations, calls, parameters, and return values.  
**Core idea:** A function expression creates a function value that can be assigned to a variable, passed to another function, or returned.

## Create a function expression

~~~js
const multiply = function (first, second) {
    return first * second;
};

console.log(multiply(4, 6));
~~~

The function is assigned to multiply. Call it by using the variable name with parentheses.

## Compare a declaration and an expression

A declaration gives the function a name directly:

~~~js
function add(first, second) {
    return first + second;
}
~~~

An expression creates a function value and assigns it to a variable:

~~~js
const addValues = function (first, second) {
    return first + second;
};
~~~

Both can be called in the same way:

~~~js
console.log(add(2, 3));
console.log(addValues(2, 3));
~~~

## Anonymous and named expressions

An anonymous function expression has no name after function. The variable name is used to call it:

~~~js
const getStatus = function () {
    return "Active";
};

console.log(getStatus());
~~~

A named function expression also has an internal function name:

~~~js
const countDown = function stepDown(number) {
    if (number <= 0) {
        return "Done";
    }

    return number + ", " + stepDown(number - 1);
};

console.log(countDown(3));
~~~

The internal name stepDown can refer to the function inside its own body. Outside, use the variable countDown.

## End the assignment with a semicolon

A function expression is part of an assignment statement, so the assignment ends with a semicolon:

~~~js
const getVersion = function () {
    return "1.0";
};
~~~

The closing brace ends the function body. The semicolon ends the assignment.

## Pass an expression as a callback

Function values can be passed to other functions:

~~~js
function runAndDescribe(action) {
    return "Result: " + action();
}

const message = runAndDescribe(function () {
    return "complete";
});

console.log(message);
~~~

This can be useful for one-time callbacks. If the function will be reused, giving it a variable name can be clearer.

## Return a function from a function

A function can create and return another function:

~~~js
function makeMultiplier(factor) {
    return function (value) {
        return value * factor;
    };
}

const triple = makeMultiplier(3);
console.log(triple(7));
~~~

The returned function remembers factor. This behavior is connected to closures, which can be studied later.

## Expressions are not available before assignment

A function declaration can be called earlier in its scope. A function expression assigned to const is available only after the assignment runs:

~~~js
const subtract = function (first, second) {
    return first - second;
};

console.log(subtract(9, 4));
~~~

Calling subtract before its const declaration would fail. Write the assignment before the first call.

## Use const for a stable function binding

Use const when the variable should keep referring to the same function:

~~~js
const formatCode = function (code) {
    return code.trim().toUpperCase();
};

console.log(formatCode(" js "));
~~~

const prevents reassigning the variable. It does not prevent calling the function.

## Common mistakes

- Forgetting the semicolon after the function expression assignment.
- Calling the function before the const assignment has run.
- Confusing the variable name with the internal name of a named expression.
- Adding parentheses when passing a function instead of passing its reference.
- Expecting the function expression body to run when it is assigned.
- Using an expression when a simple declaration would be easier to read.

## Exercises with solutions

### Exercise 1 - Store a calculation

Store a function expression that doubles a number and call it.

~~~js
const double = function (value) {
    return value * 2;
};

console.log(double(9));
~~~

### Exercise 2 - Create a named expression

Write a named function expression that returns "Ready".

~~~js
const getMessage = function readyMessage() {
    return "Ready";
};

console.log(getMessage());
~~~

### Exercise 3 - Pass a callback

Pass an anonymous function expression to a helper that calls it.

~~~js
function execute(action) {
    return action();
}

console.log(execute(function () {
    return "Callback complete";
}));
~~~

## Coding challenges with solutions

### Challenge 1 - Make a converter

Create a function that returns another function. The returned function converts a value from kilometers to meters.

~~~js
function createMeterConverter(multiplier) {
    return function (kilometers) {
        return kilometers * multiplier;
    };
}

const toMeters = createMeterConverter(1000);
console.log(toMeters(2.5));
~~~

### Challenge 2 - Store a comparison rule

Create a function expression that checks whether a number is above a threshold.

~~~js
const isAboveThreshold = function (value, threshold) {
    return value > threshold;
};

console.log(isAboveThreshold(18, 15));
console.log(isAboveThreshold(12, 15));
~~~

### Challenge 3 - Choose a function expression when needed

Store a function that formats a score, then use the returned string in a message.

~~~js
const formatScore = function (score) {
    return "Score: " + score + " points";
};

const message = "Your result - " + formatScore(84);
console.log(message);
~~~

## Review

- A function expression creates a function value and stores it in a variable or another location.
- Call the function through its variable name.
- The assignment statement ends with a semicolon.
- Pass the function reference when a callback should run later.
- A const function expression cannot be called before its assignment.

| [Previous: Understand JavaScript Function Arguments](045-understand-javascript-function-arguments.md) | [Next: Write JavaScript Arrow Functions](047-write-javascript-arrow-functions.md) |
| --- | ---: |
## References

- [Function expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/function)
