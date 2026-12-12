# Chapter 091 - Choose Regular Expression Flags

| Previous | Next |
| --- | --- |
| [Describe Patterns with Regular Expressions](090-describe-patterns-with-regular-expressions.md) | [Match Character Classes](092-match-character-classes.md) |

Flags change how a regular expression searches. Write literal flags after the closing slash, such as /word/gi.

## Case-insensitive matching with i

~~~js
console.log(/javascript/i.test("JavaScript")); // true
~~~

## Find all matches with g

~~~js
const text = "red blue red";
console.log(text.match(/red/g)); // ["red", "red"]
~~~

Without g, match returns only the first match and its capture details. With g, it returns all matched strings.

## Multi-line anchors with m

~~~js
const lines = "first line\nsecond line";
console.log(/^second/m.test(lines)); // true
~~~

m makes ^ and $ apply to line boundaries as well as the complete input boundaries.

## Dot matches line breaks with s

~~~js
console.log(/start.*end/s.test("start\nend")); // true
~~~

Without s, the dot does not match line terminators.

## Unicode-aware matching with u

~~~js
console.log(/^\u{1F680}$/u.test("🚀")); // true
~~~

Unicode mode enables code point escapes and stricter Unicode behavior.

## The global flag keeps state

~~~js
const pattern = /a/g;
console.log(pattern.test("a")); // true
console.log(pattern.test("a")); // false, lastIndex moved
pattern.lastIndex = 0;
console.log(pattern.test("a")); // true
~~~

Reset lastIndex or avoid repeated test calls with a global expression when you do not need stateful matching.

## Exercises with solutions

### Exercise 1

Match "OK" regardless of capitalization.

~~~js
console.log(/ok/i.test("Ok")); // true
~~~

### Exercise 2

Collect every digit group.

~~~js
console.log("a12 b34".match(/\d+/g)); // ["12", "34"]
~~~

## Coding challenge - Find each heading marker

Extract every uppercase marker from the input:

~~~js
const note = "TODO: build. FIXME: test.";
console.log(note.match(/[A-Z]+/g)); // ["TODO", "FIXME"]
~~~

## Key takeaways

- i ignores case, g finds repeated matches, and m changes anchor behavior across lines.
- s lets dot match line terminators.
- u enables Unicode-aware behavior.
- Global expressions have mutable lastIndex state.

| Previous | Next |
| --- | --- |
| [Describe Patterns with Regular Expressions](090-describe-patterns-with-regular-expressions.md) | [Match Character Classes](092-match-character-classes.md) |
## References

- [Regular expression flags](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions#advanced_searching_with_flags)
