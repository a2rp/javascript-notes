| [Previous: Add Comments That Explain JavaScript Code](007-add-comments-that-explain-javascript-code.md) | [Next: Change Variable Values with let](009-change-variable-values-with-let.md) |
| --- | ---: |

# 008 - Store Values with JavaScript Variables

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 007. You should recognize statements, values, and expressions.  
**Core idea:** A variable gives a value a name so a program can use it, calculate with it, or update it.

## Give a value a name

A variable is a named place for a value. Instead of repeating a number or a piece of text throughout a program, give it a useful name.

~~~js
const bookPrice = 12;
const bookCount = 3;
const orderTotal = bookPrice * bookCount;

console.log(orderTotal);
~~~

The variable names make the calculation easier to understand. The result is `36`.

## Declare and initialize a variable

Declaring a variable introduces its name. Initializing it means giving it its first value.

~~~js
const topic = "JavaScript";
let completedLessons = 2;
~~~

The declaration and first value can be written together. A `const` declaration must receive a value when it is created. A `let` declaration can be created before its first assignment:

~~~js
let selectedChapter;
console.log(selectedChapter);

selectedChapter = 8;
console.log(selectedChapter);
~~~

Before the assignment, `selectedChapter` has the value `undefined`. After the assignment, it has the number `8`.

Most of the time, initialize a variable when you declare it. This makes the program's state easier to follow.

## Choose let or const

Use `const` when you do not plan to assign a different value to the variable. Use `let` when the variable needs to be reassigned.

~~~js
const courseName = "JavaScript foundations";
let currentLesson = 8;

currentLesson = 9;

console.log(courseName, currentLesson);
~~~

The value stored in `currentLesson` changes from `8` to `9`. The `courseName` variable is not reassigned.

`const` prevents reassignment of the variable binding. It does not mean that every object or array stored in a `const` can never change. Arrays and objects are introduced later, so for now use `const` for values you will not reassign and `let` for values that need reassignment.

## Use descriptive variable names

Variable names are also called identifiers. A useful name describes the value's purpose.

~~~js
const learnerName = "Mira";
const lessonsCompleted = 4;
const isCourseFinished = false;
~~~

Names such as `x`, `y`, and `z` are valid but do not explain much. They can be useful for a tiny calculation, but use descriptive names in a larger example.

## Follow identifier rules

JavaScript variable names follow rules:

- A name can contain letters, digits, underscores, and dollar signs.
- A name must start with a letter, underscore `_`, or dollar sign `$`.
- A name cannot start with a digit.
- A name cannot contain spaces or hyphens.
- A reserved keyword such as `let`, `const`, or `if` cannot be used as a variable name.
- Names are case-sensitive.

~~~js
const learnerName = "Mira";
const _draftCount = 2;
const score2 = 95;
const $panelTitle = "Progress";
~~~

These identifiers are valid. These examples are not valid variable declarations:

~~~js
const learner-name = "Mira";
const 2score = 95;
const let = "reserved word";
~~~

Do not run the invalid examples. The first uses a hyphen, the second starts with a digit, and the third uses a reserved keyword.

## Use lower camel case for multiword names

Lower camel case is a common style for JavaScript variables. Start with a lowercase letter, then capitalize the first letter of each additional word.

~~~js
const firstName = "Mira";
const weeklyReadingGoal = 40;
let pagesReadToday = 12;
~~~

Avoid spaces and hyphens in variable names. Consistent names make code easier to scan and reduce typing mistakes.

## Remember that names are case-sensitive

Capital letters and lowercase letters are different in JavaScript.

~~~js
const pageCount = 24;
const PageCount = 30;

console.log(pageCount);
console.log(PageCount);
~~~

These are two different variables. A small change in capitalization can make the browser report that a name has not been defined. Use one spelling consistently.

## Assign a new value

The `=` symbol is the assignment operator. It stores the value on its right side in the variable on its left side.

~~~js
let points = 10;
points = 15;

console.log(points);
~~~

The second statement assigns `15` to `points`. The value is not a claim that two expressions are mathematically equal. It is an instruction to update the variable.

You can calculate a new value from the old one:

~~~js
let points = 10;
points = points + 5;

console.log(points);
~~~

JavaScript reads the old value of `points`, adds `5`, and assigns the result back to `points`.

## Work with several named values

Each variable can store a different value. Use separate declarations when it makes the program easier to read.

~~~js
const itemName = "Notebook";
const itemPrice = 4;
let itemQuantity = 2;
const deliveryFee = 3;

const subtotal = itemPrice * itemQuantity;
const total = subtotal + deliveryFee;

console.log(itemName);
console.log("Subtotal:", subtotal);
console.log("Total:", total);
~~~

This example uses `const` for values that are not reassigned and `let` for quantity, which could change.

## Variables can hold different kinds of values

Variables can store numbers, strings, and boolean values. A string is text written inside quotation marks. A number is written without quotation marks.

~~~js
const temperature = 21.5;
const learner = "Mira";
const hasStarted = true;

console.log(temperature, learner, hasStarted);
~~~

Quotation marks affect the kind of value:

~~~js
const numericValue = 7;
const textValue = "7";

console.log(numericValue + 2);
console.log(textValue + 2);
~~~

The first expression adds numbers and produces `9`. The second joins text and produces `72`. Use values that match the calculation you intend.

## Join string values

The `+` operator can join strings together. This is called concatenation.

~~~js
const givenName = "Mira";
const familyName = "Shah";
const fullName = givenName + " " + familyName;

console.log(fullName);
~~~

Template strings can also place variable values inside text:

~~~js
const learnerName = "Mira";
const completedCount = 4;
const message = `${learnerName} completed ${completedCount} lessons.`;

console.log(message);
~~~

The backticks create a template string. The `${...}` parts are replaced with the current values of the variables.

## Declare variables explicitly

Always declare variables with `const` or `let`. Avoid assigning to a name that has not been declared.

~~~js
const currentTopic = "variables";
let practiceCount = 1;
practiceCount = practiceCount + 1;

console.log(currentTopic, practiceCount);
~~~

An undeclared assignment can behave differently across script modes and may create confusing global state. Explicit declarations make the program's intent clear and help the browser detect mistakes.

## Recognize var as older syntax

Older JavaScript examples may use `var` to declare variables:

~~~js
var oldStyleCount = 3;
~~~

Modern code generally uses `const` and `let`. The behavior of `var` differs in important ways, so prefer `const` or `let` when writing new code. A later chapter will examine how these declarations differ in more detail.

## Avoid declaring many variables in one statement

JavaScript allows multiple variables in one declaration, separated by commas:

~~~js
const title = "Study plan", taskCount = 5, isReady = true;
~~~

It is legal, but separate lines are easier to read and edit:

~~~js
const title = "Study plan";
const taskCount = 5;
const isReady = true;
~~~

Prefer the second style while learning and when each value has a separate purpose.

## Practice checks

1. Declare a variable for a city name and give it a string value.
2. Declare a variable for the number of lessons completed.
3. Explain the difference between declaring and assigning a variable.
4. Read the value of a `let` variable before and after assigning it.
5. Choose `const` or `let` for a course title that will not be reassigned.
6. Choose `const` or `let` for a score that changes after each round.
7. Identify which of five sample names are valid variable identifiers.
8. Rewrite a multiword variable name in lower camel case.
9. Explain why `pageCount` and `PageCount` are different names.
10. Compare adding a number to `7` and adding a number to `"7"`.
11. Join a first and last name with a space between them.
12. Use a template string to display a name and a count.
13. Explain what `undefined` means for a declared but not yet assigned `let` variable.
14. Rewrite an undeclared assignment using an explicit declaration.

## Exercises

1. Store a book title, its price, and the number of copies in separate variables.
2. Calculate a subtotal from a unit price and quantity.
3. Add a delivery fee and display the total in a sentence.
4. Reassign a `let` variable to a new value and log both values during the program.
5. Correct a `const` declaration that is later reassigned by choosing a suitable declaration.
6. Correct an invalid variable name that contains a space.
7. Correct an invalid variable name that begins with a number.
8. Change inconsistent names such as `lessonCount`, `LessonCount`, and `lessoncount` into one consistent name.
9. Predict the result of adding a number to a numeric string, then run the expressions.
10. Build a sentence with a template string using three variables.
11. Split a comma-separated declaration into separate lines.
12. Replace a `var` declaration with `const` or `let` based on whether the value changes.

## Coding challenges

### Challenge 1 - Reading tracker values

Create variables for a reader's name, pages read yesterday, pages read today, and a weekly goal. Calculate the two-day total and the number of pages remaining to reach the goal. Display a sentence that uses the reader's name and both results.

### Challenge 2 - Small shop total

Store a product name, unit price, quantity, and delivery fee. Calculate the subtotal and final total. Use `const` for values that stay the same and `let` only for a value that should be reassigned. Display a readable receipt.

### Challenge 3 - Repair the variable list

Start with a list of poorly named or invalid variables. Rename them with valid lower camel case identifiers, declare each explicitly, and correct any value that should not be a string. Add a short explanation of each fix.

## Quick review

- A variable gives a value a name that a program can use.
- `const` is for a variable that will not be reassigned, and `let` is for one that will.
- Variable names are case-sensitive and must follow identifier rules.
- Numbers and quoted numeric text behave differently in expressions.
- Declare variables explicitly and use names that explain their purpose.

| [Previous: Add Comments That Explain JavaScript Code](007-add-comments-that-explain-javascript-code.md) | [Next: Change Variable Values with let](009-change-variable-values-with-let.md) |
| --- | ---: |
## References

- [Grammar and types: variables](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#variables)
