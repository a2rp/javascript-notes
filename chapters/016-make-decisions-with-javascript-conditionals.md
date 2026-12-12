| [Previous: Compare Values with JavaScript Comparison Operators](015-compare-values-with-javascript-comparison-operators.md) | [Next: Run Code When a Condition Is True with if](017-run-code-when-a-condition-is-true-with-if.md) |
| --- | ---: |

# 016 - Make Decisions with JavaScript Conditionals

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 015. You should know booleans, comparisons, and logical operators.  
**Core idea:** Conditional statements let a program choose which code to run based on whether a condition is true or false.

## Conditions help a program choose

A condition is an expression that JavaScript checks. Comparisons are common conditions because they return `true` or `false`.

~~~js
const lessonCount = 5;
const hasReachedGoal = lessonCount >= 5;

console.log(hasReachedGoal);
~~~

The comparison is `true`. A conditional can use that result to decide what should happen next.

## Run code when a condition is true with if

Use `if` when code should run only when a condition is true. Put the condition inside parentheses and the code block inside braces.

~~~js
const score = 86;

if (score >= 70) {
    console.log("You passed the checkpoint.");
}
~~~

Since `score >= 70` is true, JavaScript runs the code inside the braces. If the condition is false, it skips that block.

~~~js
const score = 62;

if (score >= 70) {
    console.log("You passed the checkpoint.");
}

console.log("Checkpoint checked.");
~~~

The first message is skipped, but `Checkpoint checked.` still runs because it is outside the block.

## Choose between two paths with else

Add `else` when the program should run one block if the condition is true and another block if it is false.

~~~js
const hasFinishedLesson = true;

if (hasFinishedLesson) {
    console.log("Lesson complete.");
} else {
    console.log("Continue learning.");
}
~~~

Only one of the two blocks runs. The `else` block does not have its own condition because it covers the other outcome.

## Check several possibilities with else if

Use `else if` to test another condition when earlier conditions were false. JavaScript checks the conditions from top to bottom and runs the first matching block.

~~~js
const score = 78;

if (score >= 90) {
    console.log("Excellent");
} else if (score >= 70) {
    console.log("Passed");
} else if (score >= 50) {
    console.log("Keep practicing");
} else {
    console.log("Review the lesson and try again");
}
~~~

The result is `Passed`. Although `78` is also greater than 50, JavaScript stops after finding the first true condition.

Put the most specific or highest range first when conditions overlap. If the order is wrong, a broad condition can catch a value before a more specific condition gets checked.

~~~js
const score = 95;

if (score >= 50) {
    console.log("Passed");
} else if (score >= 90) {
    console.log("Excellent");
}
~~~

This prints `Passed`, so the second branch is never reached. Reverse the checks to handle the higher score first.

## Combine conditions with logical operators

Use `&&` when both conditions must be true, and `||` when either condition can be true. Use `!` to reverse a boolean condition.

~~~js
const isSignedIn = true;
const hasCompletedProfile = true;

if (isSignedIn && hasCompletedProfile) {
    console.log("Your dashboard is ready.");
}
~~~

Both checks are true, so the message appears.

~~~js
const hasInvitation = false;
const isMember = true;

if (hasInvitation || isMember) {
    console.log("You can join the study group.");
}
~~~

At least one condition is true, so the message appears.

~~~js
const isPaused = false;

if (!isPaused) {
    console.log("The timer is running.");
}
~~~

The `!` operator reverses `false` to `true`.

## JavaScript also checks truthy and falsy values

An `if` condition does not have to be a comparison. JavaScript converts the condition to a boolean for the decision. Values such as `false`, `0`, `""`, `null`, `undefined`, and `NaN` are falsy. Most other values are truthy, including non-empty strings, arrays, and objects.

~~~js
const displayName = "Mira";

if (displayName) {
    console.log("Welcome, " + displayName);
}
~~~

The non-empty string is truthy, so the message runs.

~~~js
const searchText = "";

if (searchText) {
    console.log("Search for: " + searchText);
} else {
    console.log("Enter a search term first.");
}
~~~

The empty string is falsy, so the `else` block runs. Use this shortcut when the truthiness of a value is what you want to test. Use an explicit comparison when the exact value matters, such as checking whether a count is greater than zero.

## Select one matching option with switch

Use `switch` when one expression can match several specific values. Each `case` provides a possible match.

~~~js
const selectedDay = "Tuesday";

switch (selectedDay) {
    case "Monday":
        console.log("Plan the week.");
        break;
    case "Tuesday":
        console.log("Practice JavaScript.");
        break;
    case "Wednesday":
        console.log("Review the notes.");
        break;
    default:
        console.log("Choose a study task.");
}
~~~

The expression matches `"Tuesday"`, so that case runs. The `break` exits the switch after the match. Without it, execution continues into the next case block. `default` runs when no case matches.

Switch cases use strict matching. A number does not match a string containing the same digits.

~~~js
const menuChoice = 2;

switch (menuChoice) {
    case "2":
        console.log("Text choice");
        break;
    case 2:
        console.log("Number choice");
        break;
    default:
        console.log("No choice matched");
}
~~~

The number case runs because `menuChoice` is the number `2`.

## Use the ternary operator for a short choice

The conditional operator `? :` is a short expression for choosing between two values. It is called ternary because it uses a condition and two possible expressions.

~~~js
const isLessonComplete = true;
const status = isLessonComplete ? "Complete" : "In progress";

console.log(status);
~~~

If the condition before `?` is true, JavaScript uses the expression before `:`. Otherwise, it uses the expression after `:`.

Use a ternary for a short and clear choice. Use `if...else` when either branch needs several statements or the logic is hard to scan.

## Keep conditionals readable

Use braces even for a one-line block. Indent the code inside the braces, and choose condition names that explain what a true value means.

~~~js
const hasEnoughTime = true;

if (hasEnoughTime) {
    console.log("Start the practice exercise.");
}
~~~

For more involved decisions, calculate a boolean in a named variable first.

~~~js
const completedLessons = 8;
const requiredLessons = 6;
const canUnlockNextSection = completedLessons >= requiredLessons;

if (canUnlockNextSection) {
    console.log("The next section is unlocked.");
}
~~~

This separates the rule from the action and makes the code easier to explain.

## Practice checks

1. Explain what an `if` statement checks.
2. Predict whether the block runs when its condition is false.
3. Describe when an `else` block runs.
4. Explain how JavaScript chooses a branch in an `if...else if...else` chain.
5. Predict which branch runs when a score of 92 is checked from highest range to lowest range.
6. Explain why the order of overlapping conditions matters.
7. Write a condition that requires two boolean values to be true.
8. Write a condition that passes when either of two booleans is true.
9. Explain how `!` changes a boolean condition.
10. Name four falsy values and two truthy values.
11. Explain why a non-empty string runs an `if` block.
12. Describe what `break` does in a `switch` statement.
13. Explain when the `default` case runs.
14. Identify the condition and the two possible values in a ternary expression.

## Exercises

1. Create an `if` statement that displays a message when a number is greater than 10.
2. Add an `else` message for when the number is 10 or less.
3. Use an `else if` chain to assign a label for three score ranges.
4. Put the highest score range first and explain why.
5. Use `&&` to check that a learner is signed in and has completed the introduction.
6. Use `||` to allow access when a learner has an invitation or is already a member.
7. Use `!` to display a message when a menu is not open.
8. Test an empty string and a non-empty string as conditions.
9. Use a `switch` statement to display a study task for three named weekdays.
10. Add a `default` case to the weekday switch for any other value.
11. Remove a `break` from one case and observe how execution continues into the next case.
12. Use a ternary expression to choose between two completion labels.
13. Rewrite a nested ternary as an `if...else if...else` chain.
14. Store a comparison in a clearly named boolean variable, then use it in an `if` statement.

## Coding challenges

### Challenge 1 - Learning progress label

Store a learner's completed lesson count. Use an `if...else if...else` chain to display one of four messages for not started, in progress, nearly complete, or complete. Put the highest threshold first and explain the order.

### Challenge 2 - Study group access

Create values for whether a learner is signed in, has an invitation, and is already a member. Use logical operators in an `if...else` statement to display whether the learner can join. Include a separate message for a signed-out learner.

### Challenge 3 - Weekly study planner

Store a weekday name and use `switch` to display a different study task for at least four days. Include `break` after every case and a helpful `default` message.

### Challenge 4 - Compact status message

Create a boolean that records whether a lesson is complete. Use a ternary expression to select a short status. Then write the same decision with `if...else` and confirm that both versions produce the same message.

## Quick review

- `if` runs a block when its condition is truthy.
- `else` provides the alternative when the `if` condition is falsy.
- `else if` checks additional conditions in order, and only the first matching branch runs.
- Logical operators can combine conditions.
- A `switch` chooses between specific case values. Use `break` to stop after a matching case.
- The ternary operator is a compact expression for choosing one of two values.
- Keep conditions clear and use braces to make code blocks visible.

| [Previous: Compare Values with JavaScript Comparison Operators](015-compare-values-with-javascript-comparison-operators.md) | [Next: Run Code When a Condition Is True with if](017-run-code-when-a-condition-is-true-with-if.md) |
| --- | ---: |
## References

- [Control flow and error handling](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling)
