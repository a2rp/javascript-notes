| [Previous: Choose a Value with the JavaScript Ternary Operator](019-choose-a-value-with-the-ternary-operator.md) | [Next: Work with Boolean Values in JavaScript](021-work-with-boolean-values-in-javascript.md) |
| --- | ---: |

# 020 - Choose Among Options with JavaScript switch

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 019. You should know comparisons and conditional statements.  
**Core idea:** A `switch` statement compares one expression with a list of cases and runs the matching block.

## Match one value to one of several options

When a variable can have a few known values, a `switch` statement can make the choices easy to scan.

~~~js
const plan = "standard";

switch (plan) {
    case "basic":
        console.log("Basic tools are ready.");
        break;
    case "standard":
        console.log("Standard tools are ready.");
        break;
    case "premium":
        console.log("All tools are ready.");
        break;
    default:
        console.log("Choose a valid plan.");
}
~~~

JavaScript evaluates `plan` once, compares it with each case from top to bottom, and runs the matching case. Here, the `standard` case runs.

## Understand the structure

~~~js
switch (expression) {
    case valueOne:
        // Statements for valueOne
        break;
    case valueTwo:
        // Statements for valueTwo
        break;
    default:
        // Fallback when no case matches
}
~~~

- `switch` starts the decision.
- The expression inside parentheses is evaluated once.
- Each `case` provides a value to compare with the expression.
- `break` exits the switch after a case runs.
- `default` runs when no case matches.

## Use cases with numbers

~~~js
const menuChoice = 2;

switch (menuChoice) {
    case 1:
        console.log("Opening your profile.");
        break;
    case 2:
        console.log("Opening your saved items.");
        break;
    case 3:
        console.log("Opening settings.");
        break;
    default:
        console.log("That menu option does not exist.");
}
~~~

The value `2` matches only `case 2`. The other case blocks are skipped.

## Use cases with strings

~~~js
const fileType = "image";

switch (fileType) {
    case "image":
        console.log("Show image tools.");
        break;
    case "audio":
        console.log("Show audio tools.");
        break;
    case "video":
        console.log("Show video tools.");
        break;
    default:
        console.log("Use the general file viewer.");
}
~~~

String matching is case-sensitive. `"Image"` and `"image"` are different values.

## Add a fallback with default

`default` handles an unexpected value. It is useful even when you think the input will always be valid.

~~~js
const language = "French";
let greeting;

switch (language) {
    case "English":
        greeting = "Hello";
        break;
    case "Hindi":
        greeting = "Namaste";
        break;
    case "Japanese":
        greeting = "Konnichiwa";
        break;
    default:
        greeting = "A friendly hello";
}

console.log(greeting);
~~~

Since `French` has no matching case, `default` assigns the fallback greeting.

## Remember break

If a case does not end with `break`, execution continues into the next case. This behavior is called fall-through.

~~~js
const accessLevel = "editor";

switch (accessLevel) {
    case "editor":
        console.log("You can edit content.");
    case "admin":
        console.log("You can manage users.");
        break;
    default:
        console.log("You have read-only access.");
}
~~~

This example has no `break` after `editor`, so both the editor message and the admin message appear. Usually that is accidental. Add `break` when a case should stop:

~~~js
case "editor":
    console.log("You can edit content.");
    break;
~~~

The last case does not need `break` if there is nothing after it inside the switch, but including it consistently can make the pattern easier to remember.

## Share a block between cases

Fall-through can be intentional when several values should perform the same action. Put the case labels together, then write the shared block once.

~~~js
const day = "Saturday";

switch (day) {
    case "Saturday":
    case "Sunday":
        console.log("It is the weekend.");
        break;
    case "Monday":
    case "Tuesday":
    case "Wednesday":
    case "Thursday":
    case "Friday":
        console.log("It is a weekday.");
        break;
    default:
        console.log("Enter a valid day name.");
}
~~~

There is no code between `case "Saturday":` and `case "Sunday":`, so either value reaches the same weekend message. The `break` prevents execution from continuing into the weekday cases.

## Cases use strict comparison

`switch` uses strict equality behavior. The value and case must have the same type as well as the same value.

~~~js
const selectedCode = "2";

switch (selectedCode) {
    case 2:
        console.log("Number two");
        break;
    case "2":
        console.log("Text two");
        break;
    default:
        console.log("No match");
}
~~~

The expression is a string, so it matches `case "2"`, not `case 2`. When data may arrive in different types, convert it deliberately before the switch or add cases for the types you expect.

## Compare switch with if...else

Use `switch` when one expression is checked against several exact values. Use `if...else if` when conditions involve ranges, combined rules, or different comparisons.

~~~js
const score = 84;

if (score >= 90) {
    console.log("Excellent");
} else if (score >= 60) {
    console.log("Passed");
} else {
    console.log("Practice more");
}
~~~

This is a range check, so an `if...else if` chain is a better fit than `switch`.

## Common mistakes

- Forgetting `break` and unintentionally running the next case.
- Using `switch` for ranges such as `score >= 80`. Use `if...else if` for those rules.
- Expecting `"2"` to match the number case `2`. The types must match.
- Forgetting `default`, which can leave unexpected input without a clear response.
- Writing duplicate case values. The first matching case is used, so later duplicates cannot provide a separate path.
- Putting statements between shared case labels when you intended both labels to share one block.

## Exercises

### Exercise 1 - Month number

Create a month number from `1` to `12`. Use cases for at least four months and a `default` message for other values.

### Exercise 2 - Traffic signal

Use a string value for a traffic signal. Print a safe instruction for `red`, `yellow`, and `green`, with a fallback for an unknown color.

### Exercise 3 - Support priority

Use a priority value such as `"low"`, `"normal"`, or `"urgent"`. Print the response time for each case and use a fallback for an unrecognized priority.

### Exercise 4 - Weekend grouping

Use two case labels to print one shared message for Saturday and Sunday. Add a `default` message for a value that is not a day.

### Exercise 5 - Type matching

Switch on the string `"5"`. Add one case for the number `5`, another for the string `"5"`, and a default. Predict and then confirm which message runs.

### Exercise 6 - Fix missing breaks

Given a switch where three case blocks print messages but have no `break`, identify all the messages that run for each possible case. Add breaks so each choice prints only its own message.

## Coding challenges

### Challenge 1 - Small command menu

Create a string variable called `command` with options such as `"start"`, `"pause"`, and `"stop"`. Use a switch to print what the program should do. Include a default response, and test each command plus an unknown one.

### Challenge 2 - Shipping method

Use a `shippingMethod` string with `"pickup"`, `"standard"`, and `"express"`. Use a switch to choose a fee and store it in a variable. Give invalid methods a clear fallback, then print the fee or the error message.

### Challenge 3 - Grouped notifications

Use notification categories such as `"message"`, `"mention"`, `"reaction"`, and `"system"`. Group the first three into one shared case block and handle system notifications separately. Add a default for unknown categories. Use fall-through only for the intentional shared behavior.

## Chapter recap

- `switch` compares one expression against exact case values.
- `case` labels define the possible values.
- `break` exits a matching case and prevents accidental fall-through.
- `default` is the fallback when there is no match.
- Fall-through is useful when multiple case labels share a block.
- Matching is strict, so a number and a string with the same characters are different.
- Use `if...else if` for ranges and more complex conditions.

| [Previous: Choose a Value with the JavaScript Ternary Operator](019-choose-a-value-with-the-ternary-operator.md) | [Next: Work with Boolean Values in JavaScript](021-work-with-boolean-values-in-javascript.md) |
| --- | ---: |
## References

- [switch statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch)
