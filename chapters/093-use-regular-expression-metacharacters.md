# Chapter 093 - Use Regular Expression Metacharacters

| Previous | Next |
| --- | --- |
| [Match Character Classes](092-match-character-classes.md) | [Check Positions with Regular Expression Assertions](094-check-positions-with-regular-expression-assertions.md) |

Metacharacters have special meanings in regular expressions. They match positions or broad patterns rather than ordinary literal characters.

## Dot matches a character

~~~js
console.log(/c.t/.test("cat")); // true
console.log(/c.t/.test("cut")); // true
console.log(/c.t/.test("ct")); // false
~~~

By default, dot matches any character except line terminators. The s flag changes that behavior.

## Word boundary

\b matches a boundary between a word character and a non-word character:

~~~js
console.log(/\bcat\b/.test("a cat sleeps")); // true
console.log(/\bcat\b/.test("catalog")); // false
~~~

## Escape a metacharacter

Use a backslash when you need the literal character:

~~~js
console.log(/file\.txt/.test("file.txt")); // true
console.log(/\$5/.test("costs $5")); // true
~~~

## Common metacharacters

- Dot matches most single characters.
- Backslash introduces a shorthand, boundary, or escaped literal.
- ^ and $ match start and end positions.
- | means alternation, which chooses between patterns.
- Parentheses group parts of a pattern.

~~~js
console.log(/tea|coffee/.test("coffee break")); // true
console.log(/^(red|blue)$/.test("blue")); // true
~~~

## Exercises with solutions

### Exercise 1

Match "log" followed by any one character and then "n".

~~~js
console.log(/log.n/.test("login")); // true
~~~

### Exercise 2

Match a literal question mark.

~~~js
console.log(/\?/.test("Really?")); // true
~~~

## Coding challenge - Detect a whole word

Check for "map" as a separate word, not as part of "mapping":

~~~js
const hasMapWord = /\bmap\b/i;
console.log(hasMapWord.test("Use a map here")); // true
console.log(hasMapWord.test("mapping data")); // false
~~~

## Key takeaways

- Metacharacters express positions, alternatives, and broad matches.
- Dot matches one non-line-terminator character by default.
- Word boundaries help distinguish a whole word from part of a larger word.
- Escape special syntax to match a literal symbol.

| Previous | Next |
| --- | --- |
| [Match Character Classes](092-match-character-classes.md) | [Check Positions with Regular Expression Assertions](094-check-positions-with-regular-expression-assertions.md) |
## References

- [Regular expression assertions and boundaries](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Assertions)
