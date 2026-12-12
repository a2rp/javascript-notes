| [Previous: Format Text with JavaScript Template Literals](030-format-text-with-javascript-template-literals.md) | [Next: Search JavaScript Strings](032-find-text-inside-javascript-strings.md) |
| --- | ---: |

# 031 - Use Built-In Methods on JavaScript Strings

**Course section:** JavaScript strings  
**Prerequisites:** Chapters 001 to 030. You should know variables, functions, and string values.  
**Core idea:** String methods return useful information or a new string, while leaving the original string unchanged.

## Call a string method

Use a dot, the method name, and parentheses to call a string method:

~~~js
const language = "JavaScript";
const loudName = language.toUpperCase();

console.log(loudName);
console.log(language);
~~~

The first output is JAVASCRIPT. The second is JavaScript. The original value did not change.

Most strings are immutable. This means a method cannot edit the existing string. If you want to keep a changed result, assign the returned string to a variable.

~~~js
let greeting = "hello";
greeting = greeting.toUpperCase();

console.log(greeting);
~~~

## Read one character

Use charAt with a zero-based position to get one character:

~~~js
const word = "planet";

console.log(word.charAt(0));
console.log(word.charAt(3));
console.log(word.charAt(20));
~~~

The outputs are p, n, and an empty string. Character positions begin at zero.

The at method also reads a character by position. It can count backward from the end with a negative position:

~~~js
const word = "planet";

console.log(word.at(1));
console.log(word.at(-1));
console.log(word.at(-2));
~~~

The outputs are l, t, and e.

## Extract part of a string

slice returns a section between a start position and an end position. The start is included, while the end is not.

~~~js
const title = "Learning JavaScript";

console.log(title.slice(0, 8));
console.log(title.slice(9));
console.log(title.slice(-10));
~~~

The outputs are Learning, JavaScript, and JavaScript. A negative position counts backward from the end.

substring is another way to read a section. It treats negative positions as zero, so slice is usually more convenient when counting backward.

~~~js
const code = "JS-204";

console.log(code.substring(0, 2));
console.log(code.substring(3));
~~~

## Change letter case

toUpperCase and toLowerCase return a new string with letters in the requested case.

~~~js
const label = "Beginner Guide";

console.log(label.toUpperCase());
console.log(label.toLowerCase());
~~~

These methods are useful when you want case-insensitive comparisons. Normalize both values before comparing:

~~~js
const savedCity = "Bengaluru";
const enteredCity = "BENGALURU";

const citiesMatch =
    savedCity.toLowerCase() === enteredCity.toLowerCase();

console.log(citiesMatch);
~~~

## Remove extra edge whitespace

trim removes whitespace at the beginning and end. It does not remove spaces between words.

~~~js
const rawName = "   Mira Shah   ";
const cleanName = rawName.trim();

console.log(cleanName);
console.log(cleanName.length);
~~~

trimStart removes whitespace only from the beginning. trimEnd removes it only from the end.

~~~js
const note = "   ready   ";

console.log(note.trimStart());
console.log(note.trimEnd());
~~~

These methods help clean text entered into a form before it is stored or checked.

## Join strings with concat

concat joins the current string with one or more values and returns a new string:

~~~js
const first = "Open";
const second = "Bench";

console.log(first.concat(" ", second));
~~~

The plus operator and template literals are also common ways to combine strings. Choose the style that makes the result easiest to read.

## Repeat a string

repeat returns a string repeated the requested number of times:

~~~js
const divider = "-".repeat(12);

console.log(divider);
~~~

The count must be a non-negative number. A fractional count is rounded down.

~~~js
console.log("ha".repeat(3));
console.log("ha".repeat(0));
~~~

## Pad a string to a target length

padStart adds characters before the text until it reaches the requested total length. padEnd adds them after the text.

~~~js
const orderNumber = "42";

console.log(orderNumber.padStart(5, "0"));
console.log(orderNumber.padEnd(5, "."));
~~~

The outputs are 00042 and 42... . Padding characters repeat as needed, and the original value stays the same.

~~~js
const shortCode = "A7";

console.log(shortCode.padStart(6, "xy"));
~~~

The result is xyxyA7. Padding stops as soon as the target length is reached.

## Replace text

replace returns a new string with a matching value changed. When given a plain string, it changes only the first match.

~~~js
const oldLine = "tea and tea";
const oneChanged = oldLine.replace("tea", "coffee");

console.log(oneChanged);
console.log(oldLine);
~~~

Use replaceAll to change every matching occurrence:

~~~js
const oldLine = "tea and tea";
const allChanged = oldLine.replaceAll("tea", "coffee");

console.log(allChanged);
~~~

String matching is case-sensitive:

~~~js
console.log("React react".replaceAll("react", "JS"));
~~~

Only the lowercase match is replaced.

## Split a string into an array

split divides a string wherever a separator appears and returns an array:

~~~js
const topics = "HTML,CSS,JavaScript";
const topicList = topics.split(",");

console.log(topicList);
console.log(topicList[1]);
~~~

An empty string separator splits the value into individual UTF-16 code units. For ordinary English characters, this looks like an array of letters:

~~~js
const letters = "cat".split("");
console.log(letters);
~~~

If a string contains complex emoji or some less common characters, splitting by an empty string may separate the character into multiple code units.

## String methods return values

String methods usually create a new value. Chaining methods is possible because each method returns a string:

~~~js
const label = "   hello, JavaScript!   ";
const cleanedLabel = label.trim().toUpperCase();

console.log(cleanedLabel);
~~~

Read a chain from left to right: trim the edges, then convert the result to uppercase.

## Common mistakes

- Forgetting parentheses when calling a method. Use text.toUpperCase(), not text.toUpperCase.
- Expecting a method to change the original string. Save its returned value when you need it later.
- Using the wrong character position. String positions start at zero.
- Forgetting that the end position in slice is excluded.
- Expecting replace with a plain string to replace every match. Use replaceAll for that.
- Expecting matching to ignore uppercase and lowercase differences.
- Passing a separator that is not present to split. The result will contain the whole string as one array item.

## Exercises with solutions

### Exercise 1 - Normalize a username

Remove the extra spaces around a username and convert it to lowercase.

~~~js
const rawUsername = "   SkyCoder   ";
const username = rawUsername.trim().toLowerCase();

console.log(username);
~~~

### Exercise 2 - Build a display code

Turn the number 58 into a five-character code padded with zeroes.

~~~js
const displayCode = String(58).padStart(5, "0");
console.log(displayCode);
~~~

### Exercise 3 - Replace every separator

Change every underscore in a profile label to a space.

~~~js
const profileLabel = "front_end_developer";
const readableLabel = profileLabel.replaceAll("_", " ");

console.log(readableLabel);
~~~

### Exercise 4 - Get a file extension

Get the final three characters of a file name and make them lowercase.

~~~js
const fileName = "REPORT.PDF";
const extension = fileName.slice(-3).toLowerCase();

console.log(extension);
~~~

## Coding challenges with solutions

### Challenge 1 - Format a member name

Clean the spaces around a name, convert it to title-style display using the first character and the remaining characters, then print it.

~~~js
const rawMemberName = "   aNIKA   ";
const cleanMemberName = rawMemberName.trim().toLowerCase();
const displayName =
    cleanMemberName.charAt(0).toUpperCase() +
    cleanMemberName.slice(1);

console.log(displayName);
~~~

### Challenge 2 - Make a short receipt

Convert a comma-separated item string to an array, clean each item, and print the cleaned list.

~~~js
const itemText = " notebook , pen , ruler ";
const items = itemText
    .split(",")
    .map((item) => item.trim());

console.log(items);
~~~

### Challenge 3 - Mask an account identifier

Keep the last four characters visible and replace earlier characters with asterisks.

~~~js
const accountId = "72918463";
const visiblePart = accountId.slice(-4);
const hiddenPart = "*".repeat(accountId.length - 4);
const maskedId = hiddenPart + visiblePart;

console.log(maskedId);
~~~

If the identifier can be shorter than four characters, first decide how that case should be handled. This solution assumes there are at least four characters.

## Review

- String methods are called with dot notation and parentheses.
- A method usually returns a new string and leaves the original unchanged.
- Positions start at zero, and slice excludes its end position.
- trim, case conversion, padding, replacing, and splitting solve common text tasks.
- Chained methods run from left to right.

| [Previous: Format Text with JavaScript Template Literals](030-format-text-with-javascript-template-literals.md) | [Next: Search JavaScript Strings](032-find-text-inside-javascript-strings.md) |
| --- | ---: |
## References

- [String methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
