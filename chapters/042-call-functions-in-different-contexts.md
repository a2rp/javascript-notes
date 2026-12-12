| [Previous: Write Your First JavaScript Function](041-write-your-first-javascript-function.md) | [Next: Pass Data to JavaScript Functions](043-pass-data-to-javascript-functions.md) |
| --- | ---: |

# 042 - Call Functions in Different Contexts

**Course section:** JavaScript functions  
**Prerequisites:** Chapters 001 to 041. You should know function declarations, calls, and return values.  
**Core idea:** A function runs when it is invoked, and the value of its result depends on whether you use, store, or pass that result.

## Invoke a function

Write the function name followed by parentheses to invoke it:

~~~js
function getGreeting() {
    return "Hello from JavaScript";
}

const greeting = getGreeting();
console.log(greeting);
~~~

The body runs once for each call.

## Call and reference are different

Parentheses call the function. Without parentheses, the expression refers to the function itself:

~~~js
function getStatus() {
    return "Ready";
}

const functionValue = getStatus;
const resultValue = getStatus();

console.log(typeof functionValue);
console.log(resultValue);
~~~

functionValue contains a function. resultValue contains the returned string.

## A returned value must be used

Calling a function that returns something does not automatically display it:

~~~js
function add(first, second) {
    return first + second;
}

add(2, 3);
~~~

The result exists, but this code does not display or store it. Use the result explicitly:

~~~js
const total = add(2, 3);
console.log(total);
~~~

## Invoke a function from another function

Functions can call other functions:

~~~js
function createTitle() {
    return "Weekly update";
}

function showTitle() {
    console.log(createTitle());
}

showTitle();
~~~

This helps separate smaller tasks from the larger flow.

## Pass a function to another part of a program

A function can be stored in a variable and passed as a value. A later chapter covers function expressions and callbacks more deeply:

~~~js
function showDone() {
    console.log("Task complete");
}

const action = showDone;
action();
~~~

Notice that showDone is passed without parentheses. Writing showDone() would call it immediately and pass its result instead.

## Let an event invoke a function

In a browser, an event can invoke a function when a user interacts with the page. Register a function with addEventListener:

~~~js
const button = document.querySelector("#save-button");

function showSavedMessage() {
    console.log("Saved");
}

button.addEventListener("click", showSavedMessage);
~~~

Pass the function itself as the listener. Do not add parentheses unless you intend to call it immediately.

## Invoke a function immediately

An immediately invoked function expression is defined and called in one expression:

~~~js
(function () {
    const temporaryMessage = "This runs immediately";
    console.log(temporaryMessage);
})();
~~~

This pattern was commonly used to create a private scope before modern modules and block-scoped declarations. In new code, ordinary functions or modules are usually clearer.

## Call a function as an object method

A function stored as an object property can be called through that property:

~~~js
const notifier = {
    announce: function () {
        console.log("Update available");
    },
};

notifier.announce();
~~~

This is called a method call. The value of this can depend on how a function is called. A later object chapter explains this behavior.

## Common mistakes

- Writing a function name without parentheses and expecting the body to run.
- Adding parentheses when passing a callback and calling it too early.
- Assuming a returned value automatically appears in the console.
- Confusing a function reference with its return value.
- Registering an event listener by calling the handler immediately.
- Using an immediately invoked function when a normal function would be simpler.

## Exercises with solutions

### Exercise 1 - Store a result

Call a function and store the returned value in a variable.

~~~js
function getColor() {
    return "violet";
}

const selectedColor = getColor();
console.log(selectedColor);
~~~

### Exercise 2 - Pass a function reference

Assign a function to another variable and invoke it through that variable.

~~~js
function printReady() {
    console.log("Ready");
}

const readyAction = printReady;
readyAction();
~~~

### Exercise 3 - Use a returned value

Call a function and use its returned value inside a sentence.

~~~js
function getCity() {
    return "Pune";
}

console.log("The meeting is in " + getCity());
~~~

## Coding challenges with solutions

### Challenge 1 - Pass an event handler

Register a click handler without running it during registration.

~~~js
const button = document.querySelector("#continue-button");

function continueLesson() {
    console.log("Continue to the next lesson");
}

button.addEventListener("click", continueLesson);
~~~

### Challenge 2 - Build a two-step operation

Call one function from another, store a calculated result, and display it.

~~~js
function multiplyByThree(value) {
    return value * 3;
}

function showTriple(value) {
    const result = multiplyByThree(value);
    console.log(result);
}

showTriple(9);
~~~

### Challenge 3 - Run a one-time setup

Use an immediately invoked function to create a temporary value and print it.

~~~js
(function () {
    const setupLabel = "Workspace ready";
    console.log(setupLabel);
})();
~~~

## Review

- Parentheses invoke a function.
- A function name without parentheses refers to the function value.
- Store, display, or pass a returned result when you need it.
- Browser events can invoke registered functions later.
- How a function is called can affect its context and the value of this.

| [Previous: Write Your First JavaScript Function](041-write-your-first-javascript-function.md) | [Next: Pass Data to JavaScript Functions](043-pass-data-to-javascript-functions.md) |
| --- | ---: |
## References

- [Function.prototype.call()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
