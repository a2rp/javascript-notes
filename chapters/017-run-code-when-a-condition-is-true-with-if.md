| [Previous: Make Decisions with JavaScript Conditionals](016-make-decisions-with-javascript-conditionals.md) | [Next: Choose an Alternative with JavaScript else](018-choose-an-alternative-with-javascript-else.md) |
| --- | ---: |

# 017 - Run Code When a Condition Is True with if

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 016. You should know how to use booleans and comparison operators.  
**Core idea:** An `if` statement runs its code block only when its condition is truthy.

## The if statement makes a decision

Programs often need to do something only when a requirement is met. An `if` statement checks a condition and runs a block of code when that condition is true.

~~~js
const currentHour = 10;

if (currentHour < 18) {
    console.log("Good day");
}
~~~

The condition `currentHour < 18` is true, so JavaScript runs the `console.log()` statement.

## Write the if syntax

The condition goes inside parentheses. The code that depends on the condition goes inside braces.

~~~js
if (condition) {
    // Code that runs when the condition is true
}
~~~

The word `if` must be lowercase. JavaScript is case-sensitive, so `If` and `IF` are different names and are not valid replacements for the keyword.

## The code block runs only when its condition is true

If the condition is false, JavaScript skips the block and continues with the next statement.

~~~js
const completedLessons = 2;

if (completedLessons >= 3) {
    console.log("The next unit is ready.");
}

console.log("Progress checked.");
~~~

The first message is skipped because two is not at least three. The final message still runs because it is outside the `if` block.

## Use a comparison as a condition

Comparison operators return booleans, which makes them useful in an `if` condition.

~~~js
const score = 84;

if (score >= 70) {
    console.log("Checkpoint passed.");
}
~~~

The comparison produces `true`, so the message is displayed. You can compare values with `>`, `<`, `>=`, `<=`, `===`, and `!==`.

~~~js
const chosenTopic = "JavaScript";

if (chosenTopic === "JavaScript") {
    console.log("Open the JavaScript notes.");
}
~~~

Strict equality checks that both the value and type match.

## Store the condition in a named variable

For a condition with a clear meaning, calculate it before the `if` statement. A well-named boolean makes the decision easier to read.

~~~js
const completedLessons = 8;
const requiredLessons = 6;
const canStartNextUnit = completedLessons >= requiredLessons;

if (canStartNextUnit) {
    console.log("Start the next unit.");
}
~~~

The variable `canStartNextUnit` describes what the comparison means. The `if` statement then reads almost like a sentence.

## Combine requirements with logical AND

If an action needs more than one requirement, combine the checks with `&&`. Both sides must be true for the whole condition to be true.

~~~js
const isSignedIn = true;
const hasCompletedProfile = true;

if (isSignedIn && hasCompletedProfile) {
    console.log("Your learning dashboard is ready.");
}
~~~

The message runs only when the learner is signed in and has completed the profile.

~~~js
const age = 16;
const region = "North";

if (region === "North" && age >= 16) {
    console.log("The local study room is available.");
}
~~~

Both requirements are true, so the code runs.

## Nested if statements

An `if` statement can appear inside another `if` block. This is called a nested `if`.

~~~js
const hasAccount = true;
const hasVerifiedEmail = true;

if (hasAccount) {
    if (hasVerifiedEmail) {
        console.log("Open the member dashboard.");
    }
}
~~~

The inner check runs only when the outer check passes. Nested checks can be useful when one decision depends on another, but several levels can make code harder to follow.

When both conditions simply need to be true, combine them with `&&` instead:

~~~js
const hasAccount = true;
const hasVerifiedEmail = true;

if (hasAccount && hasVerifiedEmail) {
    console.log("Open the member dashboard.");
}
~~~

This version expresses the same requirement in one condition.

## An if condition can check truthiness

JavaScript converts an `if` condition to a boolean. You can test a boolean variable directly, or check whether a value is present.

~~~js
const hasNewMessage = true;

if (hasNewMessage) {
    console.log("You have a new message.");
}
~~~

An empty string, `0`, `false`, `null`, `undefined`, and `NaN` are falsy. A non-empty string, a nonzero number, an array, and an object are truthy.

~~~js
const searchTerm = "closures";

if (searchTerm) {
    console.log("Searching for: " + searchTerm);
}
~~~

Use this form when any non-empty value should pass. Use an explicit comparison such as `count > 0` when the exact rule matters.

## Keep the if block clear

Use braces even when the block contains one statement. Put the braces on separate lines and indent the statements inside them.

~~~js
const hasPracticeTime = true;

if (hasPracticeTime) {
    console.log("Try one exercise.");
}
~~~

Clear formatting helps show which statements depend on the condition.

## Practice checks

1. Explain what the `if` keyword does.
2. Identify where the condition goes in an `if` statement.
3. Identify where the conditional code block begins and ends.
4. Predict whether an `if` block runs when its condition is false.
5. Explain what happens to statements after the closing brace.
6. Predict the result of `if (4 > 2)`.
7. Explain why `if` must be written in lowercase.
8. Create a named boolean variable that explains a comparison.
9. Explain what `&&` requires from both sides of a condition.
10. Describe what makes an `if` inside another `if` a nested statement.
11. Explain when combining checks with `&&` is easier to read than nesting them.
12. Name three falsy values that will skip an `if` block when used directly as its condition.
13. Explain why an empty array is truthy even though it has no items.
14. Choose between a direct truthiness check and an explicit comparison for checking a positive count.

## Exercises

1. Create an `if` statement that displays a message when a number is above 10.
2. Change the number so the condition is false and observe that the block is skipped.
3. Check whether a score is at least 70 and display a success message when it is.
4. Compare a selected topic with a string using `===`.
5. Store a comparison result in a named boolean variable and use that variable in an `if` condition.
6. Check that a person is signed in and has a verified email using `&&`.
7. Write a nested `if` statement for account access, then simplify it with `&&`.
8. Test an empty string directly as an `if` condition.
9. Test a non-empty string directly as an `if` condition.
10. Test an array and an object directly as conditions and note that both are truthy.
11. Put two statements inside an `if` block and one statement after it. Identify which depend on the condition.
12. Rewrite an unclear `if` condition into a named boolean variable.

## Coding challenges

### Challenge 1 - Unlock the next lesson

Store the completed lesson count and the number required to unlock the next lesson. Create a named boolean condition and use `if` to display an unlock message when the requirement is met.

### Challenge 2 - Study room requirements

Create values for a learner's age, region, and whether the learner has an account. Use `if` with `&&` to display an access message only when all required conditions pass. Keep the condition in a clearly named boolean variable.

### Challenge 3 - Find a saved search

Store a search term in a variable. Use an `if` statement to display a search message only when the term is non-empty. Try an empty string and a non-empty string to compare the outcomes.

### Challenge 4 - Compare nested and combined checks

Choose two requirements for an action. Write one version using nested `if` statements and another using a single condition with `&&`. Run both versions with true and false combinations and check that the action only runs when both requirements pass.

## Quick review

- `if` runs its block when its condition is truthy.
- Put the condition in parentheses and the dependent statements inside braces.
- If the condition is false, JavaScript skips the block and continues afterward.
- Use comparisons to create explicit conditions.
- Use `&&` when all requirements must pass.
- Nested `if` statements are useful when checks depend on one another, but can be replaced by `&&` when all that matters is that both are true.
- Keep braces, indentation, and condition names clear.

| [Previous: Make Decisions with JavaScript Conditionals](016-make-decisions-with-javascript-conditionals.md) | [Next: Choose an Alternative with JavaScript else](018-choose-an-alternative-with-javascript-else.md) |
| --- | ---: |
## References

- [if...else statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else)
