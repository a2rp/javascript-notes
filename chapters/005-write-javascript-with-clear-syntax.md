| [Previous: Choose How JavaScript Reports Results](004-choose-how-javascript-reports-results.md) | [Next: Understand How JavaScript Runs Statements](006-understand-how-javascript-runs-statements.md) |
| --- | ---: |

# 005 - Write JavaScript with Clear Syntax

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 004. You should be able to connect a script and view its output.  
**Core idea:** JavaScript syntax is the set of rules for writing instructions that the browser can understand.

## A program is made of instructions

JavaScript code is made of statements. A statement is an instruction that performs an action, such as declaring a variable or calculating a value.

~~~js
const firstCount = 6;
const secondCount = 9;
const combinedCount = firstCount + secondCount;

console.log(combinedCount);
~~~

The browser reads these statements in order. The first two create names for values, the next statement calculates a sum, and the final statement displays it in the console.

## Use semicolons consistently

A semicolon can mark the end of a statement. JavaScript can insert semicolons in some places automatically, but relying on that can make code confusing. In these notes, statements end with semicolons.

~~~js
const city = "Bengaluru";
const yearStarted = 2026;
console.log(city, yearStarted);
~~~

Each instruction appears on its own line. This makes it easier to see where one instruction ends and the next begins.

## Use spaces and line breaks to make code readable

JavaScript generally ignores extra spaces and line breaks between tokens. Formatting helps people read code even when it does not change what the code does.

~~~js
const itemPrice = 12;
const itemQuantity = 3;
const orderTotal = itemPrice * itemQuantity;

console.log(`Order total: ${orderTotal}`);
~~~

Avoid compressing several instructions onto one line:

~~~js
const itemPrice=12;const itemQuantity=3;const orderTotal=itemPrice*itemQuantity;console.log(orderTotal);
~~~

Both snippets can run, but the first is easier to scan, edit, and debug.

## Separate a statement from an expression

An expression is code that produces a value. A statement is an instruction. Expressions often appear inside statements.

~~~js
5 + 7
~~~

The expression above produces the value `12`.

~~~js
const score = 5 + 7;
console.log(score);
~~~

The declaration and console call are statements. The expression `5 + 7` is part of the declaration statement.

Expressions can combine numbers, names, and operators:

~~~js
const subtotal = 18 * 2;
const fee = 4;
const total = subtotal + fee;

console.log(total);
~~~

Parentheses can make grouping explicit:

~~~js
const totalForThree = (18 + 4) * 3;
console.log(totalForThree);
~~~

## Recognize values in code

Values written directly in code are literals. Common examples include numbers, strings, booleans, and `null`.

~~~js
const quantity = 4;
const label = "Practice set";
const isPublished = false;
const selectedOption = null;
~~~

A variable is a named place to store or refer to a value. In these examples, `quantity`, `label`, `isPublished`, and `selectedOption` are variable names.

Numbers can be written as whole numbers or decimals:

~~~js
const wholeNumber = 42;
const decimalNumber = 6.5;
~~~

Text strings can use single or double quotation marks. Use the same style consistently within a project.

~~~js
const firstMessage = "Welcome to JavaScript.";
const secondMessage = 'Let us practice one step at a time.';
~~~

If a string begins with a quote, close it with the matching quote. The following line has a syntax error because its string is never closed:

~~~js
const message = "This string is incomplete;
~~~

## Use keywords in the right place

Keywords have a special meaning in JavaScript. For example, `const` and `let` introduce variable declarations.

~~~js
const courseName = "JavaScript";
let lessonNumber = 5;

lessonNumber = lessonNumber + 1;
console.log(courseName, lessonNumber);
~~~

Keywords are case-sensitive. `const` is a keyword, while `Const` and `CONST` are different names and do not declare a variable.

~~~js
const topic = "syntax";
console.log(topic);
~~~

Use the correct lowercase spelling when writing a keyword.

## Follow identifier naming rules

An identifier is a name you give to a variable or another part of a program. For the identifiers used in this course:

- Start with a letter, underscore `_`, or dollar sign `$`.
- After the first character, digits are allowed.
- Do not use spaces or hyphens in a variable name.
- Do not use a reserved keyword as a variable name.
- Uppercase and lowercase letters are different.

~~~js
const learnerName = "Ashish";
const _draftCount = 2;
const score2 = 95;
~~~

These are valid identifiers. The following are not valid variable names:

Do not run the following lines as JavaScript. Each one is an invalid variable declaration:

~~~js
const learner-name = "Ashish";
const 2score = 95;
const let = "reserved word";
~~~

Hyphens are subtraction operators in JavaScript, so `learner-name` would be read as one name minus another, not as a single identifier. Names also cannot begin with a digit.

## JavaScript is case-sensitive

Names that differ only in letter case are separate identifiers.

~~~js
const studentName = "Mira";
const studentname = "Dev";

console.log(studentName);
console.log(studentname);
~~~

This can cause a bug if you declare `studentName` and later type `studentname` by mistake. Keep spelling and capitalization consistent.

## Use lower camel case for multiword names

JavaScript projects commonly use lower camel case for variable names. Start with a lowercase word, then capitalize the first letter of each following word.

~~~js
const firstName = "Mira";
const readingTimeMinutes = 15;
const hasFinishedLesson = true;
~~~

Other styles exist, but hyphens are not valid inside a JavaScript identifier. Choose one naming style and use it consistently.

## Use operators to build expressions

Operators work with values. The equals sign `=` assigns a value to a variable. Arithmetic operators calculate numeric results.

~~~js
const savedPages = 8;
const newPages = 3;

const pageTotal = savedPages + newPages;
const pageDifference = savedPages - newPages;
const pageGroups = savedPages * newPages;
const pagesPerGroup = savedPages / newPages;

console.log(pageTotal, pageDifference, pageGroups, pagesPerGroup);
~~~

The plus sign can also join strings:

~~~js
const givenName = "Mira";
const familyName = "Shah";
const displayName = givenName + " " + familyName;

console.log(displayName);
~~~

An operator's meaning depends on the values around it. Later chapters explain operators and value types in more detail.

## Group related instructions with braces

Curly braces create a block of code in many JavaScript structures. For now, notice that the opening and closing braces must match and the instructions inside are indented.

~~~js
if (true) {
    const message = "This instruction is inside a block.";
    console.log(message);
}
~~~

The condition and `if` statement are covered later. Here, focus on the braces: `{` starts the block and `}` ends it. Missing or extra braces can stop a script from running.

## Read a short program from top to bottom

This example combines literals, identifiers, operators, statements, and output:

~~~js
const learner = "Mira";
const completedLessons = 3;
const plannedLessons = 5;
const remainingLessons = plannedLessons - completedLessons;
const update = `${learner} has ${remainingLessons} lessons left.`;

console.log(update);
~~~

Before running it, identify each name, value, and operator. Then predict the message. Reading code in small pieces is a useful way to understand syntax.

## Common syntax mistakes

- Leaving off a closing quote in a string.
- Misspelling a keyword such as `const`.
- Typing a variable name with different capitalization.
- Using a hyphen in a variable name.
- Forgetting a closing parenthesis, bracket, or brace.
- Writing two words as one identifier with a space.
- Placing a decimal point or operator where it does not belong.

When the browser reports a syntax error, read the message and line number. Check the line and nearby lines for unmatched punctuation or misspelled names.

## Practice checks

1. Write three statements that declare values and display a calculation.
2. Add semicolons to a short script that is missing them.
3. Reformat several statements that were written on one line.
4. Identify the expression in `const total = 7 + 8;`.
5. Label the literals and identifiers in a small program.
6. Write a number, a decimal, a string, a boolean, and `null` as values.
7. Fix a string with an unmatched quotation mark.
8. Explain why `const` and `Const` are different.
9. Decide whether `firstName`, `_count`, `$value`, and `item3` are valid identifiers.
10. Explain why `first-name` is not a single valid variable name.
11. Write a two-word identifier in lower camel case.
12. Predict the result of a short expression with parentheses.
13. Find and repair a missing brace in a block.
14. Read an error message and locate the syntax mistake it describes.

## Exercises

1. Declare a book title, a page count, and a reading status using clear names.
2. Calculate the number of pages left after reading a given amount.
3. Join a first name and a last name into one display name.
4. Rewrite unclear one-letter names using descriptive lower camel case.
5. Correct a script that uses `Const` instead of `const`.
6. Correct a script that uses `lesson-name` as a variable identifier.
7. Fix a program containing one missing quote and one missing closing parenthesis.
8. Format a dense one-line program as readable statements.
9. Use parentheses to make a calculation's intended grouping clear.
10. Write a block with matching braces and consistent indentation.
11. Make a small table of five valid identifiers and five invalid ones with a reason for each.
12. Explain the difference between a value, a variable name, an expression, and a statement.

## Coding challenges

### Challenge 1 - Study session summary

Create variables for a learner name, lessons completed, and a target number of lessons. Calculate how many remain, build a readable sentence, and print it to the console. Use descriptive lower camel case names.

### Challenge 2 - Correct the syntax

Write a short program that contains at least five syntax mistakes, such as a missing quote, misspelled keyword, invalid identifier, misplaced operator, or unmatched brace. Make a separate corrected version and explain each fix.

### Challenge 3 - Small receipt calculation

Store a product name, unit price, and quantity in variables. Calculate the subtotal, add a delivery fee, and create a sentence with the final amount. Use clear expressions and put each statement on its own line.

## Quick review

- Syntax is the set of rules JavaScript follows when reading code.
- Statements are instructions, while expressions produce values.
- Literals are values written directly in code, and identifiers are names used in code.
- JavaScript is case-sensitive, and lower camel case is a common naming style.
- Clear formatting, matching punctuation, and consistent semicolons make code easier to read.

| [Previous: Choose How JavaScript Reports Results](004-choose-how-javascript-reports-results.md) | [Next: Understand How JavaScript Runs Statements](006-understand-how-javascript-runs-statements.md) |
| --- | ---: |
## References

- [Lexical grammar](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar)
