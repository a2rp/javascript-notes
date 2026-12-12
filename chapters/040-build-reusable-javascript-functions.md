| [Previous: Work with JavaScript BigInt Values](039-work-with-javascript-bigint-values.md) | [Next: Write Your First JavaScript Function](041-write-your-first-javascript-function.md) |
| --- | ---: |

# 040 - Build Reusable JavaScript Functions

**Course section:** JavaScript functions  
**Prerequisites:** Chapters 001 to 039. You should know variables, conditions, loops, strings, and numbers.  
**Core idea:** A function groups instructions under a name so you can run the same useful behavior whenever your program needs it.

## Why functions help

Without a function, the same instructions may need to be copied in several places. A function gives that behavior one reusable name:

~~~js
console.log("Welcome, Nia!");
console.log("Welcome, Ravi!");
~~~

Instead, define a function that can work with different names:

~~~js
function welcomePerson(name) {
    console.log("Welcome, " + name + "!");
}

welcomePerson("Nia");
welcomePerson("Ravi");
~~~

The function keeps the greeting logic in one place.

## The main pieces of a function

A function declaration has a name, optional parameters, a body, and a pair of braces:

~~~js
function addNumbers(first, second) {
    return first + second;
}
~~~

- function begins the declaration.
- addNumbers is the function name.
- first and second are parameters that receive values.
- The body contains the instructions.
- return sends a result back to the caller.

## Define and call a function

Defining a function creates it. Calling it runs its body:

~~~js
function showStatus() {
    console.log("The app is ready.");
}

showStatus();
~~~

The parentheses in showStatus() call the function. Writing only showStatus refers to the function value without running it.

## Give a function information

Pass values between parentheses when calling a function. These values are arguments. The named placeholders in the definition are parameters:

~~~js
function makeLabel(topic) {
    console.log("Topic: " + topic);
}

makeLabel("functions");
~~~

Here topic is a parameter, and "functions" is the argument.

## Return a result

Use return when another part of the program needs the function's result:

~~~js
function rectangleArea(width, height) {
    return width * height;
}

const area = rectangleArea(6, 4);
console.log(area);
~~~

return ends the current function call. Statements after it do not run:

~~~js
function getMessage() {
    return "Done";
    console.log("This line is not reached");
}

console.log(getMessage());
~~~

## Reuse a function in more than one expression

A returned value can be stored, displayed, or passed to another function:

~~~js
function double(value) {
    return value * 2;
}

const firstResult = double(7);
const secondResult = double(12) + 1;

console.log(firstResult);
console.log(secondResult);
~~~

## Keep function work focused

A small function is easier to understand and reuse:

~~~js
function isLongEnough(text) {
    return text.length >= 8;
}

console.log(isLongEnough("JavaScript"));
console.log(isLongEnough("CSS"));
~~~

This function answers one clear question. A caller can decide what to do with true or false.

## Functions can use values from outside

A function can read variables from an outer scope, but passing a value directly often makes dependencies clearer:

~~~js
const taxRate = 0.1;

function addTax(price) {
    return price + price * taxRate;
}

console.log(addTax(100));
~~~

The function depends on taxRate outside its parameter list. A later chapter explains scope in detail.

## Common mistakes

- Defining a function and expecting it to run without a call.
- Calling a function without parentheses.
- Confusing a parameter name with the argument value.
- Expecting console.log to return a value to the caller.
- Forgetting return when another part of the program needs a result.
- Writing instructions after return and expecting them to run.
- Copying the same logic instead of calling one reusable function.

## Exercises with solutions

### Exercise 1 - Define and call a function

Create a function named showReady that prints "Ready", then call it.

~~~js
function showReady() {
    console.log("Ready");
}

showReady();
~~~

### Exercise 2 - Use a parameter

Create a function that prints a greeting for a provided name.

~~~js
function greet(name) {
    console.log("Hello, " + name);
}

greet("Asha");
~~~

### Exercise 3 - Return a calculation

Create a function that returns the total of two values.

~~~js
function getTotal(first, second) {
    return first + second;
}

console.log(getTotal(8, 5));
~~~

## Coding challenges with solutions

### Challenge 1 - Convert minutes to seconds

Write a reusable function that converts a number of minutes to seconds.

~~~js
function minutesToSeconds(minutes) {
    return minutes * 60;
}

console.log(minutesToSeconds(3));
console.log(minutesToSeconds(12));
~~~

### Challenge 2 - Make a short profile sentence

Write a function that accepts a name and a role and returns one sentence.

~~~js
function createProfileSentence(name, role) {
    return name + " works as a " + role + ".";
}

const sentence = createProfileSentence("Mina", "developer");
console.log(sentence);
~~~

### Challenge 3 - Calculate a discounted price

Write a function that accepts a price and discount percentage, then returns the discounted price.

~~~js
function discountedPrice(price, discountPercent) {
    const discount = price * (discountPercent / 100);
    return price - discount;
}

console.log(discountedPrice(80, 25));
~~~

## Review

- A function stores reusable instructions behind a name.
- A function declaration does not run until it is called.
- Parameters describe inputs and arguments provide actual values.
- return provides a result and ends the current function call.
- Small functions are easier to read, test, and reuse.

| [Previous: Work with JavaScript BigInt Values](039-work-with-javascript-bigint-values.md) | [Next: Write Your First JavaScript Function](041-write-your-first-javascript-function.md) |
| --- | ---: |
## References

- [Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
