# Chapter 094 - Check Positions with Regular Expression Assertions

| Previous | Next |
| --- | --- |
| [Use Regular Expression Metacharacters](093-use-regular-expression-metacharacters.md) | [Group Parts of a Regular Expression](095-group-parts-of-a-regular-expression.md) |

Assertions check a position or surrounding context without consuming those characters as part of the match.

## Start and end anchors

~~~js
console.log(/^Code/.test("Code notes")); // true
console.log(/notes$/.test("Code notes")); // true
console.log(/^Code$/.test("Code")); // true, entire string
~~~

Use both anchors when the complete input must match the pattern.

## Word boundaries

~~~js
console.log(/\bgo\b/.test("go now")); // true
console.log(/\Bgo\B/.test("ongoing")); // true
~~~

\b matches a word boundary. \B matches a position that is not a word boundary.

## Lookahead assertions

~~~js
const hasUnit = /\d+(?=px)/;
console.log("width 24px".match(hasUnit)[0]); // 24
~~~

Positive lookahead (?=...) requires a pattern to follow without including it in the match. Negative lookahead (?!...) requires that pattern not to follow:

~~~js
console.log(/cat(?!fish)/.test("catnap")); // true
console.log(/cat(?!fish)/.test("catfish")); // false
~~~

## Lookbehind assertions

~~~js
const afterDollar = /(?<=\$)\d+/;
console.log("$25".match(afterDollar)[0]); // 25
~~~

Positive lookbehind checks what comes before. Negative lookbehind (?<!...) requires that the preceding pattern not be present. Lookbehind support is available in modern JavaScript runtimes.

## Exercises with solutions

### Exercise 1

Require the complete string to be exactly three digits.

~~~js
console.log(/^\d{3}$/.test("204")); // true
console.log(/^\d{3}$/.test("204x")); // false
~~~

### Exercise 2

Find a number only when it is followed by "kg", without including kg in the result.

~~~js
console.log("5kg".match(/\d+(?=kg)/)[0]); // 5
~~~

## Coding challenge - Check a safe suffix

Match a lowercase identifier only when it is not followed by a digit:

~~~js
const identifier = /^[a-z]+(?!\d)$/;
console.log(identifier.test("alpha")); // true
console.log(identifier.test("alpha2")); // false
~~~

## Key takeaways

- Anchors and boundaries check positions.
- Lookahead checks following context without consuming it.
- Lookbehind checks preceding context without consuming it.
- Use anchors for full-string validation and avoid overly complex expressions.

| Previous | Next |
| --- | --- |
| [Use Regular Expression Metacharacters](093-use-regular-expression-metacharacters.md) | [Group Parts of a Regular Expression](095-group-parts-of-a-regular-expression.md) |
## References

- [Assertions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Assertions)
