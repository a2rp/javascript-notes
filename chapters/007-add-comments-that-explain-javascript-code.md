| [Previous: Understand How JavaScript Runs Statements](006-understand-how-javascript-runs-statements.md) | [Next: Store Values with JavaScript Variables](008-store-values-with-javascript-variables.md) |
| --- | ---: |

# 007 - Add Comments That Explain JavaScript Code

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 006. You should recognize JavaScript statements and know how to run a script.  
**Core idea:** Comments are notes in source code that help explain decisions or temporarily keep code from running.

## Comments are for people reading the code

JavaScript ignores comments when it runs a program. A comment does not display on the web page or appear as output in the console.

~~~js
// Show the title in the developer console.
const pageTitle = "Study notes";
console.log(pageTitle);
~~~

The browser runs the declaration and the console call. You can add a comment to explain a decision, without changing the result:

~~~js
const pageTitle = "Study notes";
console.log(pageTitle);
~~~

The code still has the same behavior. A useful comment usually explains why the code is written a certain way, or gives context that is not obvious from the code itself.

## Write a single-line comment

Start a single-line comment with two forward slashes: `//`. Everything after those slashes on that line is ignored by JavaScript.

~~~js
// Keep this title short so it fits on a narrow screen.
const pageTitle = "Study notes";
~~~

A comment can also follow an instruction on the same line:

~~~js
const maxAttempts = 3; // Stop after three tries.
~~~

Put a space after the slashes so the note is easy to read. Keep a comment close to the code it explains.

## Explain a reason, not the obvious action

This comment repeats exactly what the statement already says:

~~~js
// Add 1 to the count.
count = count + 1;
~~~

This comment gives a reason that is not clear from the code:

~~~js
// Include the first attempt so the displayed total matches the activity log.
count = count + 1;
~~~

Comments should help someone understand a decision, a limitation, or a non-obvious rule. If the code is already clear, a comment may add clutter.

## Write a multi-line comment

Start a block comment with `/*` and end it with `*/`. Everything between those markers is ignored by JavaScript, including line breaks.

~~~js
/*
The sample data below is used while the page is being designed.
Replace it with saved data when that feature is added.
*/
const savedItems = ["Notebook", "Pen"];
~~~

Block comments can span one or many lines. Use them when one note needs more space. For a short note, a single-line comment is usually easier to scan.

## Temporarily disable a line

You can add `//` before an instruction to stop that line from running while you test another option.

~~~js
const selectedColor = "blue";
// const selectedColor = "green";

console.log(selectedColor);
~~~

Only the first declaration runs. This can be useful during a quick experiment, but remove abandoned code instead of leaving many commented-out alternatives in a finished project.

## Temporarily disable several lines

A block comment can temporarily disable multiple statements:

~~~js
/*
console.log("This message will not appear.");
console.log("This instruction is also skipped.");
*/

console.log("This message still appears.");
~~~

The final console call is outside the comment, so JavaScript runs it.

Use this technique only for a short test. A version-control history or a clearly named variable is usually better than keeping old code commented in the finished file.

## Comments can contain symbols that look like code

Inside a comment, JavaScript treats the text as a note. A slash or quote in a comment does not start a string or run a method.

~~~js
// This path is an example: scripts/app.js
const scriptPath = "scripts/app.js";
~~~

The `//` inside the string value is part of the text because it appears inside quotation marks. It does not start a comment there.

~~~js
const guideUrl = "https://example.com/guide";
console.log(guideUrl);
~~~

The URL contains two forward slashes, but the browser reads it as part of the quoted string.

## Avoid placing block comments inside block comments

JavaScript block comments do not nest. If a block comment contains another `/*`, the first `*/` ends the comment, which can leave unexpected text in the program.

~~~js
/* Outer note begins here.
   /* This inner marker does not start a nested comment. */
   Code after the inner marker is no longer inside the comment.
*/
~~~

Avoid this pattern. Use separate single-line comments or rewrite the note so there is only one block-comment pair.

## Keep comments accurate

A stale comment can be more confusing than no comment. When code changes, update or remove any note that no longer describes it.

~~~js
const discountRate = 0.1;
const itemPrice = 50;
const finalPrice = itemPrice * (1 - discountRate);
~~~

If the discount changes to 15 percent, update the value and any comment or label that describes the discount. Comments should agree with the current behavior.

## Practice checks

1. Add a single-line comment above a variable declaration.
2. Add an end-of-line comment after a console statement.
3. Use a multi-line comment to describe temporary sample data.
4. Explain why a comment does not appear in the console.
5. Rewrite a comment that merely repeats the next line of code.
6. Temporarily disable one console instruction with `//`.
7. Temporarily disable two instructions with a block comment.
8. Explain why old commented-out code should be removed when no longer needed.
9. Put a file path containing `/` in a string and explain why it still works.
10. Find the closing marker that ends a block comment.
11. Explain why nested block comments can cause confusing results.
12. Update a stale comment after changing the code it describes.
13. Decide whether a short explanation should use a single-line or block comment.
14. Identify which instructions execute in a snippet containing comments.

## Exercises

1. Write a three-statement program and add one helpful comment about its purpose.
2. Add a comment that explains why a value has a particular limit.
3. Turn one line of code into a comment and predict what changes.
4. Turn a group of console calls into a block comment.
5. Create a string containing a web address and a comment containing a file path.
6. Repair a block comment that ends too early.
7. Remove a comment that repeats an obvious variable assignment.
8. Rewrite a vague comment so it explains a decision.
9. Correct a comment that describes a previous version of the code.
10. Review a short file and decide which comments are useful and which are clutter.
11. Show how a commented-out line can help test an alternative value.
12. Explain the difference between code that is commented out and code that is deleted.

## Coding challenges

### Challenge 1 - Explain a reading total

Create variables for pages read on two days, calculate the total, and display it. Add one comment that explains the purpose of the calculation and one comment that would be unnecessary. Remove the unnecessary comment before finishing.

### Challenge 2 - Test two messages

Create two possible welcome messages. Use a single-line comment to disable one message while testing the other. Then remove the unused alternative and keep only the selected version.

### Challenge 3 - Document a small limit

Build a small counter that can increase only up to a chosen limit. Add a useful note explaining why the limit exists. Change the limit and update the note so it remains accurate.

## Quick review

- `//` starts a single-line comment.
- `/*` and `*/` surround a block comment.
- Comments help people understand code, but JavaScript ignores them when running it.
- Comments can temporarily disable code during a short test.
- Keep comments useful, accurate, and close to the code they explain.

| [Previous: Understand How JavaScript Runs Statements](006-understand-how-javascript-runs-statements.md) | [Next: Store Values with JavaScript Variables](008-store-values-with-javascript-variables.md) |
| --- | ---: |
## References

- [Lexical grammar: comments](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#comments)
