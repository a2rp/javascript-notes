# Chapter 098 - Create Regular Expression Objects

| Previous | Next |
| --- | --- |
| [Build Practical Regular Expression Patterns](097-build-practical-regular-expression-patterns.md) | [Use Regular Expression Search Methods](099-use-regular-expression-search-methods.md) |

Regular expressions are RegExp objects. Create one with literal syntax for a fixed pattern or with the constructor when the pattern or flags are dynamic.

## Literal and constructor

~~~js
const fixed = /hello/i;
const dynamic = new RegExp("hello", "i");

console.log(fixed.test("Hello")); // true
console.log(dynamic.test("Hello")); // true
~~~

When building a constructor pattern from user text, escape regex syntax if the text should be treated literally:

~~~js
function escapePattern(text) {
    const special = ".*+?^$" + "{}()|[]\\";
    return Array.from(text, (character) =>
        special.includes(character) ? "\\" + character : character
    ).join("");
}

const searchText = "a+b";
const literalSearch = new RegExp(escapePattern(searchText), "i");
console.log(literalSearch.test("Use a+b here")); // true
~~~

## Inspect pattern information

~~~js
const pattern = /hello/gi;

console.log(pattern.source); // hello
console.log(pattern.flags); // gi
console.log(pattern.global); // true
console.log(pattern.ignoreCase); // true
~~~

Other properties include multiline, dotAll, unicode, sticky, and hasIndices in runtimes that support those flags.

## Global expression state

Global and sticky RegExp objects update lastIndex after test or exec:

~~~js
const letter = /a/g;
console.log(letter.lastIndex); // 0
console.log(letter.test("a")); // true
console.log(letter.lastIndex); // 1
~~~

Reset lastIndex to 0 before starting a new stateful search.

## Reuse patterns

~~~js
const postalCode = /^\d{5}$/;
const codes = ["10001", "abc", "90210"];
const validCodes = codes.filter((code) => postalCode.test(code));

console.log(validCodes); // ["10001", "90210"]
~~~

## Exercises with solutions

### Exercise 1

Create a case-insensitive pattern from a string.

~~~js
const pattern2 = new RegExp("ready", "i");
console.log(pattern2.test("READY")); // true
~~~

### Exercise 2

Read the flags from a RegExp.

~~~js
const expression = /item/g;
console.log(expression.flags); // g
~~~

## Coding challenge - Build a configurable exact search

Use a dynamic term and ignore case:

~~~js
const term = "JavaScript";
const exact = new RegExp("^" + escapePattern(term) + "$", "i");
console.log(exact.test("javascript")); // true
~~~

## Key takeaways

- Use regex literals for fixed expressions and RegExp for dynamic ones.
- Escape dynamic literal text before inserting it into a pattern.
- RegExp exposes its source, flags, and individual flag properties.
- Global and sticky patterns maintain lastIndex state.

| Previous | Next |
| --- | --- |
| [Build Practical Regular Expression Patterns](097-build-practical-regular-expression-patterns.md) | [Use Regular Expression Search Methods](099-use-regular-expression-search-methods.md) |
## References

- [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
