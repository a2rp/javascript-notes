| [Previous: Build Reusable JavaScript Functions](040-build-reusable-javascript-functions.md) | [Next: Call Functions in Different Contexts](042-call-functions-in-different-contexts.md) |
| --- | ---: |

# 041 - Write Your First JavaScript Function

**Course section:** JavaScript functions  
**Prerequisites:** Chapters 001 to 040. You should know variables, expressions, and console output.  
**Core idea:** A function declaration gives a reusable block of instructions a name, and a function call runs those instructions.

## Function declaration shape

~~~js
function sayHello() {
    console.log("Hello!");
}
~~~

This declaration contains:

1. The function keyword.
2. A name that follows JavaScript naming rules.
3. Parentheses for optional parameters.
4. A braced function body.

Use a descriptive name that explains the action. Function names commonly use camelCase and begin with a verb, such as calculateTotal or showMessage.

## Defining is not calling

Declaring a function does not run its body:

~~~js
function showWelcome() {
    console.log("Welcome to the course.");
}

console.log("The function is defined.");
~~~

The welcome message does not appear until the function is called:

~~~js
showWelcome();
~~~

Call the function by writing its name followed by parentheses.

## Call a function more than once

The same function can run as many times as needed:

~~~js
function showDivider() {
    console.log("------------");
}

showDivider();
console.log("Chapter 1");
showDivider();
console.log("Chapter 2");
showDivider();
~~~

If the output or behavior needs to vary, add parameters in the next step of learning.

## Function declarations can be called earlier

Function declarations are initialized before their surrounding code runs. This means a declaration can be called earlier in the same scope:

~~~js
displayStatus();

function displayStatus() {
    console.log("Online");
}
~~~

This behavior is called hoisting and is explained in its own chapter. For clarity, many codebases still prefer defining a function before the first place it is called.

## Use braces to group instructions

The statements between braces belong to the function body:

~~~js
function printChecklist() {
    console.log("Open the editor");
    console.log("Write the code");
    console.log("Run the program");
}

printChecklist();
~~~

All three statements run in order when the function is called.

## Naming and syntax rules

Function names are case-sensitive:

~~~js
function saveDraft() {
    console.log("Draft saved");
}

saveDraft();
// savedraft() and SaveDraft() are different names.
~~~

Names can include letters, digits, underscores, and dollar signs, but cannot begin with a digit. Prefer clear names without unusual punctuation.

## Common mistakes

- Writing the body but forgetting to call the function.
- Calling it without parentheses.
- Misspelling the function name or changing its capitalization.
- Leaving out a closing brace or parenthesis.
- Naming a function with a digit as its first character.
- Expecting a declaration to print something by itself.

## Exercises with solutions

### Exercise 1 - Declare a function

Declare a function named showStart that prints "Start".

~~~js
function showStart() {
    console.log("Start");
}
~~~

### Exercise 2 - Call the function

Call showStart two times.

~~~js
showStart();
showStart();
~~~

### Exercise 3 - Write a function body

Create a function that prints three steps in order: plan, build, review.

~~~js
function showSteps() {
    console.log("Plan");
    console.log("Build");
    console.log("Review");
}

showSteps();
~~~

## Coding challenges with solutions

### Challenge 1 - Reuse a status message

Create a function that prints a loading message, and call it before and after another message.

~~~js
function showLoading() {
    console.log("Loading...");
}

showLoading();
console.log("Preparing dashboard");
showLoading();
~~~

### Challenge 2 - Create a named score display

Write a function named showScore that prints a fixed score and call it twice.

~~~js
function showScore() {
    console.log("Current score: 10");
}

showScore();
showScore();
~~~

### Challenge 3 - Group a setup sequence

Create a function that prints a three-line setup sequence and run it once.

~~~js
function prepareWorkspace() {
    console.log("Create a file");
    console.log("Add the first function");
    console.log("Run the example");
}

prepareWorkspace();
~~~

## Review

- A function declaration creates a named reusable block.
- Defining a function does not run its body.
- Call a function by writing its name followed by parentheses.
- Statements in the function body run in order.
- Clear names make function calls easier to understand.

| [Previous: Build Reusable JavaScript Functions](040-build-reusable-javascript-functions.md) | [Next: Call Functions in Different Contexts](042-call-functions-in-different-contexts.md) |
| --- | ---: |
## References

- [Function declaration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function)
