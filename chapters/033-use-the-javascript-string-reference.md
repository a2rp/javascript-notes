| [Previous: Find Text Inside JavaScript Strings](032-find-text-inside-javascript-strings.md) | [Next: Work with JavaScript Numbers](034-work-with-javascript-numbers.md) |
| --- | ---: |

# 033 - Use the JavaScript String Reference

**Course section:** JavaScript strings  
**Prerequisites:** Chapters 001 to 032. You should know string values, methods, and search results.  
**Core idea:** A reference page helps you quickly choose a string property or method, then verify its expected inputs and returned value.

## What a reference is for

A tutorial explains ideas step by step. A reference is a quick lookup tool. Use one when you already know the kind of task and need to confirm a method name, argument, or result.

String operations commonly help you:

- Read a string's length or one character.
- Extract part of a string.
- Change letter case or remove edge whitespace.
- Add padding, repeat text, or replace content.
- Search for text or split a string into parts.

## Read common string properties

| Property | What it tells you | Example |
| --- | --- | --- |
| length | Number of UTF-16 code units in the string | name.length |

~~~js
const courseName = "JavaScript";
console.log(courseName.length);
~~~

The result is 10. length is a property, so it does not use parentheses.

## Read and extract characters

| Method | What it does |
| --- | --- |
| at(position) | Returns a character at a position and supports negative positions |
| charAt(position) | Returns a character at a non-negative position |
| slice(start, end) | Extracts part of a string, excluding the end position |
| substring(start, end) | Extracts part of a string, treating negative positions as zero |

~~~js
const word = "coding";

console.log(word.at(-1));
console.log(word.charAt(0));
console.log(word.slice(1, 4));
console.log(word.substring(3));
~~~

The results are g, c, odi, and ing.

## Format and combine text

| Method | What it does |
| --- | --- |
| toUpperCase() | Returns an uppercase string |
| toLowerCase() | Returns a lowercase string |
| trim() | Removes whitespace from both edges |
| trimStart() | Removes whitespace from the beginning |
| trimEnd() | Removes whitespace from the end |
| concat(value) | Joins strings and returns a new string |
| repeat(count) | Returns the string repeated count times |
| padStart(length, fill) | Adds text at the beginning to reach a target length |
| padEnd(length, fill) | Adds text at the end to reach a target length |

~~~js
const rawCode = "  js-8  ";
const cleanCode = rawCode.trim().toUpperCase();
const paddedCode = cleanCode.padStart(8, "0");

console.log(cleanCode);
console.log(paddedCode);
console.log("ha".repeat(2));
~~~

These methods return new strings. They do not modify the original value.

## Replace or divide text

| Method | What it does |
| --- | --- |
| replace(search, replacement) | Replaces the first matching value or regular expression result |
| replaceAll(search, replacement) | Replaces every matching value |
| split(separator) | Divides a string into an array at each separator |

~~~js
const message = "red, blue, red";

console.log(message.replace("red", "green"));
console.log(message.replaceAll("red", "green"));
console.log(message.split(", "));
~~~

replace and replaceAll are case-sensitive when searching for plain text.

## Search text

| Method | Result |
| --- | --- |
| indexOf(value) | First matching position, or -1 |
| lastIndexOf(value) | Last matching position, or -1 |
| includes(value) | true when the text is present, otherwise false |
| startsWith(value) | true when the string begins with the value |
| endsWith(value) | true when the string ends with the value |
| search(pattern) | Position of the first text or regular expression match |
| match(pattern) | Match information, or null when no match exists |
| matchAll(pattern) | Iterator containing all matches for a global pattern |

~~~js
const fileName = "notes.js";

console.log(fileName.includes("notes"));
console.log(fileName.startsWith("note"));
console.log(fileName.endsWith(".js"));
console.log(fileName.indexOf("."));
~~~

## Match the tool to the task

### Need a yes or no answer?

Use includes, startsWith, or endsWith.

~~~js
const email = "hello@example.test";
const hasAtSign = email.includes("@");
console.log(hasAtSign);
~~~

### Need a position?

Use indexOf or lastIndexOf for plain text. Use search when a regular expression is useful.

~~~js
const sentence = "Build, test, and build again.";
console.log(sentence.indexOf("build"));
console.log(sentence.lastIndexOf("build"));
~~~

### Need the matching values?

Use match for match data, or matchAll to collect repeated matches and their positions.

~~~js
const measurements = "width 12, height 8";
const values = [...measurements.matchAll(/\d+/g)].map(
    (match) => Number(match[0]),
);

console.log(values);
~~~

### Need an array of parts?

Use split with the separator between items.

~~~js
const tags = "html|css|javascript";
console.log(tags.split("|"));
~~~

## Understand positions and lengths

String positions begin at zero. A method that uses a start and end position usually includes the start and stops before the end.

~~~js
const label = "browser";

console.log(label.slice(0, 3));
console.log(label.slice(3, 7));
~~~

The results are bro and wser. JavaScript string length counts UTF-16 code units. Many common characters take one code unit, but some emoji use two. If you need the number of Unicode code points, Array.from can count them:

~~~js
const symbol = "🌟";

console.log(symbol.length);
console.log(Array.from(symbol).length);
~~~

The first result is 2 and the second is 1.

## Safe string comparisons

Most plain-text search methods are case-sensitive. Convert both values to the same case when a case-insensitive comparison is intended:

~~~js
const savedRole = "Developer";
const enteredRole = "DEVELOPER";

console.log(savedRole.toLowerCase() === enteredRole.toLowerCase());
~~~

Trim user-entered spaces when they should not affect a comparison:

~~~js
const savedCode = "alpha";
const enteredCode = "  ALPHA ";

const matches =
    savedCode.toLowerCase() === enteredCode.trim().toLowerCase();

console.log(matches);
~~~

## Reference lookup checklist

1. Describe the task in plain language.
2. Decide whether the result should be a string, number, boolean, array, or iterator.
3. Pick a property or method that returns that kind of value.
4. Check whether positions start at zero and whether the end position is included.
5. Check what happens when no match is found.
6. Try a small example, including an edge case.

## Common mistakes

- Adding parentheses after length. It is a property.
- Expecting a string method to mutate the original string.
- Forgetting that a missing indexOf match returns -1.
- Treating match as always returning an array. It can return null.
- Using matchAll with a regular expression without the global flag.
- Comparing differently cased values without normalizing them.
- Forgetting that length counts UTF-16 code units, not always visible characters.

## Exercises with solutions

### Exercise 1 - Pick a method for a prefix

Check whether a protocol string begins with https.

~~~js
const protocol = "https://";
console.log(protocol.startsWith("https"));
~~~

### Exercise 2 - Pick a method for a repeated match

Find all occurrences of the word "code" in a sentence, regardless of case.

~~~js
const line = "Code daily and share your CODE";
const results = line.match(/code/gi);

console.log(results);
~~~

### Exercise 3 - Pick a method for delimited values

Convert a semicolon-separated list to an array.

~~~js
const skills = "HTML;CSS;JavaScript";
console.log(skills.split(";"));
~~~

## Coding challenges with solutions

### Challenge 1 - Create a clean tag list

Split a pipe-separated string, trim each tag, remove empty tags, and convert the rest to lowercase.

~~~js
const rawTags = " React | CSS || JavaScript ";
const cleanTags = rawTags
    .split("|")
    .map((tag) => tag.trim().toLowerCase())
    .filter((tag) => tag !== "");

console.log(cleanTags);
~~~

### Challenge 2 - Summarize a search

Search a sentence for a phrase and print either its position or a not-found message.

~~~js
const paragraph = "Small steps make steady progress.";
const phrase = "steady";
const position = paragraph.indexOf(phrase);

if (position === -1) {
    console.log("Phrase not found");
} else {
    console.log("Phrase found at", position);
}
~~~

### Challenge 3 - Count visible Unicode code points

Count the code points in a string that contains regular letters and an emoji.

~~~js
const reaction = "Nice work 🌟";
const visibleCount = Array.from(reaction).length;

console.log(visibleCount);
~~~

## Review

- Use a reference to quickly confirm a method's input and return type.
- Choose the method based on the result you need.
- Check boundary behavior, case sensitivity, and no-match behavior.
- String positions and length use UTF-16 code units.
- String methods return values and leave their source string unchanged.

| [Previous: Find Text Inside JavaScript Strings](032-find-text-inside-javascript-strings.md) | [Next: Work with JavaScript Numbers](034-work-with-javascript-numbers.md) |
| --- | ---: |
## References

- [String reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
