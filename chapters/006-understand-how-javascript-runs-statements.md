| [Previous: Write JavaScript with Clear Syntax](005-write-javascript-with-clear-syntax.md) | [Next: Add Comments That Explain JavaScript Code](007-add-comments-that-explain-javascript-code.md) |
| --- | ---: |

# 006 - Understand How JavaScript Runs Statements

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 005. You should recognize values, expressions, and basic JavaScript syntax.  
**Core idea:** A JavaScript program is a sequence of statements that the browser reads and runs.

## Programs contain instructions

A computer program gives a computer instructions. In JavaScript, these instructions are written as statements. Many statements together make up a program.

~~~js
const firstNumber = 14;
const secondNumber = 6;
const difference = firstNumber - secondNumber;

console.log(difference);
~~~

The browser runs these statements in order. It creates the first value, creates the second, calculates their difference, and then writes the result to the console.

## Read statements in order

The order of instructions matters because a later statement can use a value created earlier.

~~~js
const startingPoints = 20;
const pointsEarned = 7;
const currentPoints = startingPoints + pointsEarned;

console.log(currentPoints);
~~~

The result is `27`. If you try to use a value before it has been declared, the program may report an error.

~~~js
const currentPoints = startingPoints + pointsEarned;
const startingPoints = 20;
const pointsEarned = 7;
~~~

This order does not work with these `const` declarations. Move the declarations above the statement that uses them.

## Statements can declare and assign values

A declaration statement introduces a variable name. An assignment statement stores a value in a variable that can be reassigned.

~~~js
const course = "JavaScript";
let completedLessons = 2;

completedLessons = 3;
console.log(course, completedLessons);
~~~

`const` is used here for a name that will not be reassigned. `let` is used for the lesson count because its value changes. The details of variables will be covered in a later chapter.

## Statements can calculate values

An expression produces a value, and it can be part of a statement.

~~~js
const ticketPrice = 9;
const ticketCount = 4;
const totalCost = ticketPrice * ticketCount;
~~~

The expression `ticketPrice * ticketCount` produces a number. The declaration statement stores that result in `totalCost`.

You can use parentheses to make a group of calculations happen first:

~~~js
const snackPrice = 3;
const drinkPrice = 2;
const groupSize = 5;
const sharedCost = (snackPrice + drinkPrice) * groupSize;
~~~

The expression inside the parentheses is calculated before multiplication.

## Statements can call methods

A method call asks an object to do something. `console.log` is a method call that sends a value to the developer console.

~~~js
const message = "The lesson is ready.";
console.log(message);
~~~

The method call is a statement because it performs an action. It does not need to be stored in a variable.

## End statements with semicolons

Semicolons separate statements. They are not required in every JavaScript situation, but writing them consistently makes statement boundaries clear.

~~~js
const firstTask = "Read the example";
const secondTask = "Change one value";
console.log(firstTask);
console.log(secondTask);
~~~

Several statements can technically appear on one line when separated by semicolons:

~~~js
const width = 4; const height = 3; const area = width * height;
~~~

For learning and maintenance, put one statement per line instead:

~~~js
const width = 4;
const height = 3;
const area = width * height;
~~~

## Use whitespace to make statements easier to read

Whitespace includes spaces, tabs, and line breaks. JavaScript often ignores extra whitespace between values and operators, but people use it to make code readable.

These two declarations have the same meaning:

~~~js
const total = 8 + 5;
const total=8+5;
~~~

Spaces around operators make the expression easier to read. Use indentation to show which statements belong inside a code block.

## Break long statements at clear points

When a statement is too long to read comfortably, split it at a place that keeps the expression clear.

~~~js
const weeklyReadingTotal = pagesOnMonday
    + pagesOnTuesday
    + pagesOnWednesday;
~~~

This example assumes the three page counts already exist. Keeping each addition visible makes the calculation easier to check.

You can also split a long function call across lines:

~~~js
console.log(
    "Pages read this week:",
    pagesOnMonday + pagesOnTuesday + pagesOnWednesday,
);
~~~

The closing parenthesis and semicolon finish the call statement.

## Group statements into a block

Curly braces group statements together. Blocks are used with functions and other structures. A function is introduced in a later chapter, but its braces make a useful first example.

~~~js
function showStudyPlan() {
    const firstStep = "Review the notes";
    const nextStep = "Try the exercises";

    console.log(firstStep);
    console.log(nextStep);
}
~~~

The statements between `{` and `}` form the function body. Indentation makes it clear which instructions belong inside the block.

## Use keywords to identify statement actions

Some statements begin with a keyword. A keyword is a reserved word that has a special meaning in JavaScript.

~~~js
const subject = "JavaScript";
let visitCount = 1;

visitCount = visitCount + 1;
console.log(subject, visitCount);
~~~

`const` declares a value that will not be reassigned. `let` declares a value that can be reassigned. Keywords cannot be used as variable names.

More keywords appear as you learn conditions, functions, loops, and error handling. For example, `if` can run a block based on a condition, and `function` declares a function.

~~~js
if (true) {
    console.log("This block runs because the condition is true.");
}
~~~

This example introduces the shape of an `if` statement. Conditions and decision-making are explained in their own chapters.

## Statements can update a web page

A statement can select an element and assign new text to it.

~~~html
<p id="lesson-status">Waiting for JavaScript.</p>
<script>
    const status = document.querySelector("#lesson-status");
    status.textContent = "The script ran and updated this message.";
</script>
~~~

The first statement selects the paragraph. The next statement changes its text. Since this script appears after the paragraph, the element exists when the statements run.

## Put a sequence of statements in an external file

The browser runs statements in a linked JavaScript file in their written order, following the script-loading behavior from Chapter 003.

~~~html
<script src="study-plan.js" defer></script>
~~~

Contents of `study-plan.js`:

~~~js
const topic = "JavaScript statements";
const tasks = 4;
const message = `${topic} has ${tasks} practice tasks.`;

console.log(message);
~~~

The HTML connects the file, and the statements in the file execute one after another.

## Practice checks

1. Identify the statements in a short JavaScript program.
2. Predict the result when statements run from top to bottom.
3. Move a calculation so its variables are declared before it is used.
4. Separate three statements that are written on one line.
5. Add semicolons to a short sequence of statements.
6. Add spaces around operators in a calculation.
7. Split a long expression across multiple lines without changing its result.
8. Identify the expression inside a declaration statement.
9. Identify a method call statement in a script.
10. Add indentation to statements inside a block.
11. Name the keyword that declares a value that can be reassigned.
12. Name the keyword that declares a value that should not be reassigned.
13. Explain how a statement can update a paragraph in a page.
14. Explain why statement order can change the result or cause an error.

## Exercises

1. Write four statements that calculate and log the total of three item prices.
2. Declare a starting balance, add a deposit, and display the updated balance.
3. Reorder a program so every value is declared before it is used.
4. Rewrite several one-line instructions as separate, readable statements.
5. Format a long calculation with one clear operation per line.
6. Create a block containing two declarations and two console calls.
7. Write an `if` block that logs a message when its condition is true.
8. Select a paragraph and update its text with a statement.
9. Move an inline sequence of statements into an external JavaScript file.
10. Find and fix a missing closing brace in a short block.
11. Explain which statements create values and which perform an action.
12. Draw arrows showing the order in which statements in a sample program run.

## Coding challenges

### Challenge 1 - Daily reading counter

Create statements that store the number of pages read on three days, calculate the total, calculate the daily average, and display both results. Use one statement per line and descriptive names.

### Challenge 2 - Step-by-step travel estimate

Store a distance, an average speed, and a break duration. Calculate travel time, add the break duration, and display a readable estimate. Use parentheses where they make the calculation clearer.

### Challenge 3 - Study plan sequence

Create a function with a block containing at least four statements. The statements should prepare a topic name, count practice tasks, create a summary message, and display it. Call the function after its declaration and observe the order of execution.

## Quick review

- A JavaScript program is a sequence of statements.
- Statements run in order, so declare values before using them.
- Semicolons and one statement per line make the sequence easier to read.
- Expressions produce values that statements can store, display, or use.
- Curly braces group statements into a block, and indentation shows the grouping.

| [Previous: Write JavaScript with Clear Syntax](005-write-javascript-with-clear-syntax.md) | [Next: Add Comments That Explain JavaScript Code](007-add-comments-that-explain-javascript-code.md) |
| --- | ---: |
## References

- [Statements and declarations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements)
