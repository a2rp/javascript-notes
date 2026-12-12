| [Previous: Choose Among Options with JavaScript switch](020-choose-among-options-with-javascript-switch.md) | [Next: Combine Conditions with JavaScript Logical Operators](022-combine-conditions-with-javascript-logical-operators.md) |
| --- | ---: |

# 021 - Work with Boolean Values in JavaScript

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 020. You should know comparisons and conditional statements.  
**Core idea:** A boolean represents one of two values, `true` or `false`, and comparisons produce booleans that guide program decisions.

## A value for yes or no

JavaScript has a primitive data type called Boolean. It has exactly two values:

~~~js
const isAvailable = true;
const isArchived = false;

console.log(isAvailable);
console.log(isArchived);
~~~

Use booleans to represent a state that has two possibilities, such as enabled or disabled, ready or not ready, or accepted or rejected.

The boolean literals must be lowercase and must not be wrapped in quotes.

~~~js
const isReady = true;
const statusText = "true";
~~~

`isReady` is a boolean. `statusText` is a string containing four characters. They are different types.

## Comparisons produce boolean values

Comparison operators evaluate to either `true` or `false`.

~~~js
const temperature = 23;

console.log(temperature > 20);  // true
console.log(temperature < 10);  // false
console.log(temperature === 23); // true
console.log(temperature !== 23); // false
~~~

This is why comparisons work inside conditions. The result of `temperature > 20` is a boolean that JavaScript can use to choose a path.

## Store a comparison result

A comparison can be assigned to a variable when that result will be reused.

~~~js
const completedTasks = 5;
const hasFinishedMinimum = completedTasks >= 5;

console.log(hasFinishedMinimum); // true
~~~

A descriptive boolean variable can make a later condition easier to read:

~~~js
if (hasFinishedMinimum) {
    console.log("Minimum reached.");
}
~~~

## Use booleans with if statements

~~~js
const hasPermission = true;

if (hasPermission) {
    console.log("You can open this page.");
} else {
    console.log("Access is not available.");
}
~~~

When a variable already holds a boolean, use it directly as the condition. You usually do not need to write `hasPermission === true`.

~~~js
// Clear
if (hasPermission) {
    console.log("Allowed");
}

// Longer without adding meaning
if (hasPermission === true) {
    console.log("Allowed");
}
~~~

## Boolean values can control repeated work

A boolean can keep track of whether a process should continue. This example introduces the idea without relying on a loop:

~~~js
let isRunning = true;

console.log(isRunning); // true

isRunning = false;
console.log(isRunning); // false
~~~

In later lessons, a boolean condition can determine when a loop should continue or stop.

## Convert a value to a boolean

The `Boolean()` function converts a value to its truthy or falsy boolean form.

~~~js
console.log(Boolean(8));        // true
console.log(Boolean(0));        // false
console.log(Boolean("hello"));  // true
console.log(Boolean(""));       // false
~~~

Comparisons already produce booleans, so wrapping a comparison in `Boolean()` is usually unnecessary.

~~~js
const seatsLeft = 3;

console.log(seatsLeft > 0);           // true
console.log(Boolean(seatsLeft > 0));  // also true, but extra work
~~~

## Understand truthy and falsy values

JavaScript can test values that are not already booleans in a condition. Values that behave like true are called truthy. Values that behave like false are called falsy.

These values are falsy:

~~~js
Boolean(false);      // false
Boolean(0);          // false
Boolean(-0);         // false
Boolean("");         // false
Boolean(null);       // false
Boolean(undefined);  // false
Boolean(NaN);        // false
~~~

Most other values are truthy, including non-empty strings and all objects:

~~~js
Boolean(true);      // true
Boolean(12);        // true
Boolean(-4);        // true
Boolean("false");   // true
Boolean(" ");       // true
Boolean([]);        // true
Boolean({});        // true
~~~

The string `"false"` is truthy because it is a non-empty string. An empty array and an empty object are truthy too. This surprises many beginners, so check the actual value and its type when a condition behaves unexpectedly.

## Use truthiness in a condition carefully

A non-empty name can be checked directly:

~~~js
const displayName = "Mina";

if (displayName) {
    console.log("Welcome, " + displayName + ".");
} else {
    console.log("Please add a name.");
}
~~~

This condition treats an empty string as missing. If the program should accept a value like `0`, write an explicit comparison instead of relying on truthiness.

~~~js
const availableTickets = 0;

if (availableTickets > 0) {
    console.log("Tickets are available.");
} else {
    console.log("No tickets are available.");
}
~~~

The explicit comparison explains the rule more clearly than checking `availableTickets` by itself.

## Compare a primitive boolean with a string

Values can look similar when printed but still have different types.

~~~js
const answer = false;
const answerText = "false";

console.log(typeof answer);     // "boolean"
console.log(typeof answerText); // "string"
console.log(answer === answerText); // false
~~~

Use `typeof` when learning or debugging types. It returns a string describing a value's type.

## Use Boolean(), not Boolean objects

A boolean literal is a simple primitive value:

~~~js
const isComplete = false;
~~~

Avoid creating Boolean objects with `new Boolean()`. An object containing false is still an object and is truthy in a condition, which can lead to confusing behavior.

~~~js
const primitiveFlag = false;
const objectFlag = new Boolean(false);

console.log(typeof primitiveFlag); // "boolean"
console.log(typeof objectFlag);   // "object"

if (objectFlag) {
    console.log("This runs because objectFlag is an object.");
}
~~~

Use the lowercase boolean literals `true` and `false` for ordinary program state.

## Common mistakes

- Writing `True` or `False` with capital letters. The boolean literals are lowercase.
- Wrapping a boolean literal in quotes and accidentally making it a string.
- Thinking `"false"` is falsy. It is a non-empty string, so it is truthy.
- Thinking an empty array or empty object is falsy. Both are truthy.
- Using a boolean object created with `new Boolean()` instead of a primitive boolean.
- Using a bare number as a condition when the rule should be explicit, such as checking whether a count is greater than zero.
- Comparing a boolean to `true` when the boolean variable itself already expresses the condition.

## Exercises

### Exercise 1 - Boolean values

Create two variables, one for whether a book is available and one for whether it is checked out. Assign appropriate boolean values and print them.

### Exercise 2 - Comparison results

Create a variable for a person's age. Store whether the person is at least 18 in a new boolean variable, then print the result.

### Exercise 3 - Can submit

Create boolean variables for whether a form is complete and whether the user accepted the terms. Print each value and use an if statement to show a message when the form is complete.

### Exercise 4 - Convert values

Call `Boolean()` with `0`, `1`, an empty string, a non-empty string, `null`, an empty array, and an empty object. Predict each result before running the code.

### Exercise 5 - Truthy string

Compare `Boolean("false")` with `Boolean(false)`. Explain why their results are different.

### Exercise 6 - Explicit count check

Create a variable called `messagesUnread`. Use a comparison to print whether there are unread messages, including when the value is `0`.

## Coding challenges

### Challenge 1 - Account status

Create boolean values for whether an account is verified, active, and locked. Print a clear status message for each value using if statements. Make sure a locked account is never described as active, even if its active flag is true.

### Challenge 2 - Truthiness explorer

Create an array of values that includes `false`, `0`, `""`, `null`, `undefined`, `NaN`, `"0"`, `"false"`, `[]`, and `{}`. Print each value and the result of converting it with `Boolean()`. Record which values are falsy.

### Challenge 3 - Ticket availability

Create a number of tickets and a boolean for whether sales are open. Print `Available` only when sales are open and at least one ticket remains. Otherwise print a message that explains whether sales are closed or the tickets are sold out.

## Chapter recap

- A boolean is a primitive value that is either `true` or `false`.
- Boolean literals are lowercase and have no quotation marks.
- Comparisons return booleans.
- `Boolean(value)` converts a value to its truthy or falsy form.
- `false`, `0`, `-0`, `""`, `null`, `undefined`, and `NaN` are falsy.
- Non-empty strings, arrays, and objects are truthy, including `"false"`, `[]`, and `{}`.
- Prefer explicit comparisons when they make the rule easier to understand.
- Use primitive booleans and avoid `new Boolean()`.

| [Previous: Choose Among Options with JavaScript switch](020-choose-among-options-with-javascript-switch.md) | [Next: Combine Conditions with JavaScript Logical Operators](022-combine-conditions-with-javascript-logical-operators.md) |
| --- | ---: |
## References

- [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
