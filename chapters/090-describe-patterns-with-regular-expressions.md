# Chapter 090 - Describe Patterns with Regular Expressions

| Previous | Next |
| --- | --- |
| [Create Random Values with JavaScript](089-create-random-values-with-javascript.md) | [Choose Regular Expression Flags](091-choose-regular-expression-flags.md) |

A regular expression describes a text pattern. JavaScript can use a pattern to test text, find matches, extract parts, or replace content.

## Create a regular expression

~~~js
const pattern = /cat/;
console.log(pattern.test("black cat")); // true
console.log(pattern.test("black dog")); // false
~~~

The slash syntax is called a regular expression literal. RegExp can also create a pattern from a string:

~~~js
const word = new RegExp("cat");
console.log(word.test("cat nap")); // true
~~~

Use the constructor when the pattern is built dynamically. Literal syntax is usually clearer for fixed patterns.

## Match a position

~~~js
console.log(/^Start/.test("Start here")); // true
console.log(/end$/.test("the end")); // true
~~~

^ matches the start of the input, and $ matches the end. Without anchors, the pattern can match anywhere inside the text.

## Test, match, and replace

~~~js
const digits = /\d+/;
console.log(digits.test("order 42")); // true
console.log("order 42".match(digits)[0]); // 42
console.log("a-b-c".replace(/-/g, " ")); // a b c
~~~

## Escape special characters

Characters such as ., *, +, ?, and parentheses have special meanings. Use a backslash to match one literally:

~~~js
console.log(/3\.14/.test("value 3.14")); // true
~~~

## Use patterns carefully

Regular expressions are good for finding or checking text patterns, but they are not a complete parser for nested languages such as HTML. Keep patterns readable, and validate user input with clear rules.

## Exercises with solutions

### Exercise 1

Check whether a string contains the word "blue".

~~~js
console.log(/blue/.test("deep blue")); // true
~~~

### Exercise 2

Check that the text starts with "ID-".

~~~js
console.log(/^ID-/.test("ID-204")); // true
~~~

## Coding challenge - Find a ticket number

Extract the first sequence of digits from a ticket label:

~~~js
const ticket = "Ticket #583 is ready";
const match = ticket.match(/\d+/);
console.log(match[0]); // 583
~~~

## Key takeaways

- A regular expression describes a text pattern.
- Use test to check, match to find, and replace to transform text.
- Anchors match positions at the start or end.
- Escape special characters when you want their literal value.

| Previous | Next |
| --- | --- |
| [Create Random Values with JavaScript](089-create-random-values-with-javascript.md) | [Choose Regular Expression Flags](091-choose-regular-expression-flags.md) |
## References

- [Regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions)
