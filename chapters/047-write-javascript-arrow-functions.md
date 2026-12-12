| [Previous: Store Functions in Expressions](046-store-functions-in-expressions.md) | [Next: Schedule Work with JavaScript Timers](048-schedule-work-with-javascript-timers.md) |
| --- | ---: |

# 047 - Write JavaScript Arrow Functions

**Course section:** JavaScript functions  
**Prerequisites:** Chapters 001 to 046. You should know function expressions, parameters, callbacks, and return values.  
**Core idea:** Arrow functions are a compact function expression syntax, with their own rules for parameters, returns, and this.

## Write an arrow function

An arrow function uses the arrow symbol =>:

~~~js
const add = (first, second) => {
    return first + second;
};

console.log(add(4, 7));
~~~

Arrow functions are expressions, so you can assign them to variables or pass them as values.

## Use an expression body

When the body is one expression, omit the braces and return keyword. The expression is returned automatically:

~~~js
const square = (number) => number * number;

console.log(square(6));
~~~

This is called an implicit return.

## Write parameters

With no parameters, include empty parentheses:

~~~js
const getGreeting = () => "Hello!";
console.log(getGreeting());
~~~

With one parameter, parentheses are optional:

~~~js
const double = value => value * 2;
console.log(double(8));
~~~

Parentheses are required when there are multiple parameters:

~~~js
const difference = (first, second) => first - second;
console.log(difference(10, 3));
~~~

Keeping parentheses around one parameter is a common style because it is easy to expand later.

## Use a block body for multiple steps

When the function needs more than one statement, use braces and write return explicitly when a result is needed:

~~~js
const formatScore = (name, score) => {
    const cleanName = name.trim();
    const roundedScore = Math.round(score);
    return cleanName + ": " + roundedScore;
};

console.log(formatScore("  Nia ", 87.6));
~~~

Braces without return produce undefined:

~~~js
const multiplyWithoutReturn = (first, second) => {
    first * second;
};

console.log(multiplyWithoutReturn(3, 4));
~~~

For a single expression, remove the braces or add return.

## Return an object literal

Wrap an object literal in parentheses so JavaScript treats it as an expression body:

~~~js
const makePoint = (x, y) => ({ x, y });

console.log(makePoint(3, 5));
~~~

Without parentheses, the braces would be treated as a function body.

## Use arrows for callbacks

Arrow functions are useful for short callback behavior:

~~~js
const prices = [12, 20, 8];
const withTax = prices.map((price) => price * 1.1);

console.log(withTax);
~~~

They can also be passed directly to event registration:

~~~js
const button = document.querySelector("#notify-button");

button.addEventListener("click", () => {
    console.log("Button clicked");
});
~~~

## Arrow functions inherit this

An arrow function does not create its own this value. It uses this from the surrounding code. Because of that, an arrow function is usually not the right choice for an object method that needs this to refer to the object:

~~~js
const member = {
    name: "Ravi",
    describe() {
        return this.name;
    },
};

console.log(member.describe());
~~~

Use a method shorthand or a regular function when the function needs its own this. A later chapter explains this in more detail.

## Arrow functions do not have their own arguments object

Use rest parameters to collect values in an arrow function:

~~~js
const total = (...values) =>
    values.reduce((sum, value) => sum + value, 0);

console.log(total(2, 4, 6));
~~~

## Common mistakes

- Omitting parentheses for a zero-parameter function.
- Forgetting parentheses around multiple parameters.
- Using braces for a one-line body but forgetting return.
- Returning an object literal without wrapping it in parentheses.
- Using an arrow as an object method when the method needs its own this.
- Expecting an arrow function to have its own arguments object.
- Calling an arrow function before its const assignment runs.

## Exercises with solutions

### Exercise 1 - Create a short expression body

Write an arrow function that converts hours to minutes.

~~~js
const hoursToMinutes = (hours) => hours * 60;
console.log(hoursToMinutes(2));
~~~

### Exercise 2 - Use no parameters

Write an arrow function that returns a fixed status message.

~~~js
const getStatus = () => "All systems ready";
console.log(getStatus());
~~~

### Exercise 3 - Return an object

Create an arrow function that returns an object with a title and page count.

~~~js
const makeBook = (title, pages) => ({ title, pages });
console.log(makeBook("Tiny Lessons", 48));
~~~

## Coding challenges with solutions

### Challenge 1 - Filter passing scores

Use an arrow callback to keep scores of 60 or more.

~~~js
const scores = [45, 72, 60, 91, 38];
const passingScores = scores.filter((score) => score >= 60);

console.log(passingScores);
~~~

### Challenge 2 - Build a list of labels

Convert an array of names into uppercase labels.

~~~js
const names = ["Ari", "Mina", "Dev"];
const labels = names.map((name) => name.toUpperCase());

console.log(labels);
~~~

### Challenge 3 - Create a configurable formatter

Return an arrow function that adds a prefix to a message.

~~~js
const makeFormatter = (prefix) => (message) => prefix + ": " + message;
const showInfo = makeFormatter("INFO");

console.log(showInfo("Build complete"));
~~~

## Review

- Arrow functions are function expressions that use =>.
- A concise expression body returns its value automatically.
- A block body needs an explicit return to produce a value.
- Wrap an object literal in parentheses when returning it implicitly.
- Arrow functions inherit this and have no own arguments object.

| [Previous: Store Functions in Expressions](046-store-functions-in-expressions.md) | [Next: Schedule Work with JavaScript Timers](048-schedule-work-with-javascript-timers.md) |
| --- | ---: |
## References

- [Arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
