| [Previous: Pass Data to JavaScript Functions](043-pass-data-to-javascript-functions.md) | [Next: Understand JavaScript Function Arguments](045-understand-javascript-function-arguments.md) |
| --- | ---: |

# 044 - Return Values from JavaScript Functions

**Course section:** JavaScript functions  
**Prerequisites:** Chapters 001 to 043. You should know function calls and parameters.  
**Core idea:** return sends a value from a function back to the code that called it and immediately ends that function call.

## Return a value

~~~js
function getWelcomeMessage() {
    return "Welcome back!";
}

const message = getWelcomeMessage();
console.log(message);
~~~

The function call is replaced by its returned value wherever it is used.

## Return a calculated result

~~~js
function multiply(first, second) {
    return first * second;
}

const result = multiply(6, 7);
console.log(result);
~~~

The returned result can be assigned to a variable or used directly in another expression:

~~~js
console.log(multiply(3, 4) + 2);
~~~

## Return different kinds of values

A function can return a number, string, boolean, array, object, or another value:

~~~js
function isAvailable(quantity) {
    return quantity > 0;
}

function makeTags() {
    return ["javascript", "learning"];
}

console.log(isAvailable(3));
console.log(makeTags());
~~~

Choose a return type that makes the function easy to use consistently.

## Return ends the current call

When JavaScript reaches return, it exits that function call. Later statements in that call do not run:

~~~js
function getResult() {
    console.log("Before");
    return "Finished";
    console.log("After");
}

console.log(getResult());
~~~

The "After" line is unreachable.

## Use an early return

An early return handles a special case before the main work:

~~~js
function getDiscountedPrice(price, discountPercent) {
    if (price < 0 || discountPercent < 0 || discountPercent > 100) {
        return null;
    }

    return price - price * (discountPercent / 100);
}

console.log(getDiscountedPrice(100, 20));
console.log(getDiscountedPrice(100, 140));
~~~

This keeps the main calculation easy to see.

## A function without return gives undefined

If a function reaches its end without a return statement, its result is undefined:

~~~js
function printTotal(first, second) {
    console.log(first + second);
}

const result = printTotal(4, 5);
console.log(result);
~~~

The sum appears from console.log, but the function itself returns undefined. Displaying a value is different from returning it.

## Return undefined explicitly when needed

return without a value also ends the function and returns undefined:

~~~js
function getOptionalLabel(showLabel) {
    if (!showLabel) {
        return;
    }

    return "Member";
}

console.log(getOptionalLabel(false));
console.log(getOptionalLabel(true));
~~~

Use a more meaningful value such as null when the function needs to signal an intentional missing result.

## Keep the value on the same line as return

Put the returned expression on the same line as return:

~~~js
function getCount() {
    return 5;
}

console.log(getCount());
~~~

A line break immediately after return can cause JavaScript to insert a semicolon, returning undefined:

~~~js
function getUnexpectedCount() {
    return
        5;
}

console.log(getUnexpectedCount());
~~~

This prints undefined. Keep the expression beside return or put parentheses around a multi-line expression.

~~~js
function getReadableTotal(first, second) {
    return (
        first +
        second
    );
}

console.log(getReadableTotal(3, 4));
~~~

## Common mistakes

- Forgetting return when the caller needs a result.
- Treating console.log as if it returns the displayed value.
- Writing useful work after return and expecting it to run.
- Putting a line break immediately after return.
- Using inconsistent result types without documenting or handling them.
- Calling a function and discarding its result when it should be stored or displayed.

## Exercises with solutions

### Exercise 1 - Return a greeting

Write a function that returns a greeting string.

~~~js
function makeGreeting(name) {
    return "Hello, " + name;
}

console.log(makeGreeting("Tara"));
~~~

### Exercise 2 - Return a calculation

Write a function that returns the perimeter of a rectangle.

~~~js
function rectanglePerimeter(width, height) {
    return 2 * (width + height);
}

console.log(rectanglePerimeter(5, 3));
~~~

### Exercise 3 - Stop for invalid input

Return null for a negative value and otherwise return its square.

~~~js
function squareIfValid(value) {
    if (value < 0) {
        return null;
    }

    return value * value;
}

console.log(squareIfValid(4));
console.log(squareIfValid(-4));
~~~

## Coding challenges with solutions

### Challenge 1 - Calculate a shipping fee

Return zero for orders of 500 or more. Otherwise return a shipping fee of 40.

~~~js
function getShippingFee(orderTotal) {
    if (orderTotal >= 500) {
        return 0;
    }

    return 40;
}

console.log(getShippingFee(650));
console.log(getShippingFee(250));
~~~

### Challenge 2 - Build a summary object

Return an object with a title and the number of words in that title.

~~~js
function summarizeTitle(title) {
    const words = title.trim().split(/\s+/);

    return {
        title,
        wordCount: title.trim() === "" ? 0 : words.length,
    };
}

console.log(summarizeTitle("Functions make code reusable"));
~~~

### Challenge 3 - Return a safe average

Return null when the list is empty. Otherwise return the average of its values.

~~~js
function average(values) {
    if (values.length === 0) {
        return null;
    }

    const total = values.reduce((sum, value) => sum + value, 0);
    return total / values.length;
}

console.log(average([4, 6, 8]));
console.log(average([]));
~~~

## Review

- return sends a value back to the caller.
- return ends the current function call immediately.
- A function without a returned value gives undefined.
- console.log displays a value but does not return it from your function.
- Keep a returned expression on the same line as return.

| [Previous: Pass Data to JavaScript Functions](043-pass-data-to-javascript-functions.md) | [Next: Understand JavaScript Function Arguments](045-understand-javascript-function-arguments.md) |
| --- | ---: |
## References

- [return statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/return)
