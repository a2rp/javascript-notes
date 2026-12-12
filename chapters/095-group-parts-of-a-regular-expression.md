# Chapter 095 - Group Parts of a Regular Expression

| Previous | Next |
| --- | --- |
| [Check Positions with Regular Expression Assertions](094-check-positions-with-regular-expression-assertions.md) | [Control Repetition with Quantifiers](096-control-repetition-with-quantifiers.md) |

Parentheses group parts of a regular expression. Capturing groups also save the text they match so code can read or reuse it.

## Capture a group

~~~js
const datePattern = /(\d{4})-(\d{2})-(\d{2})/;
const parts = "2025-09-18".match(datePattern);

console.log(parts[0]); // full match
console.log(parts[1]); // year
console.log(parts[2]); // month
console.log(parts[3]); // day
~~~

## Named capture groups

~~~js
const pattern = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
const match = "2025-09-18".match(pattern);

console.log(match.groups.year); // 2025
console.log(match.groups.month); // 09
~~~

Names can make a pattern's result easier to read.

## Non-capturing groups

Use (?:...) to group alternatives or repetition without adding a capture:

~~~js
const filePattern = /(?:jpg|png|gif)$/i;
console.log(filePattern.test("photo.PNG")); // true
~~~

## Backreferences

A backreference requires the same text as an earlier capture:

~~~js
const repeatedWord = /\b(\w+)\s+\1\b/i;
console.log(repeatedWord.test("very very")); // true
console.log(repeatedWord.test("very nice")); // false
~~~

Named backreferences use a group name:

~~~js
const pair = /(?<letter>[A-Z])-\k<letter>/;
console.log(pair.test("Q-Q")); // true
~~~

## Exercises with solutions

### Exercise 1

Capture the first and last names from a two-word string.

~~~js
const nameMatch = "Ari Rao".match(/^(\w+)\s+(\w+)$/);
console.log(nameMatch[1]); // Ari
console.log(nameMatch[2]); // Rao
~~~

### Exercise 2

Match either "gray" or "grey" using a group.

~~~js
console.log(/gr(a|e)y/.test("grey")); // true
~~~

## Coding challenge - Read a version number

Capture major, minor, and patch numbers:

~~~js
const version = "4.12.3".match(/^(?<major>\d+)\.(?<minor>\d+)\.(?<patch>\d+)$/);
console.log(version.groups.major); // 4
console.log(version.groups.minor); // 12
console.log(version.groups.patch); // 3
~~~

## Key takeaways

- Capturing groups save matched text.
- Named groups make match data descriptive.
- Non-capturing groups organize a pattern without extra captures.
- Backreferences can require repeated text to match exactly.

| Previous | Next |
| --- | --- |
| [Check Positions with Regular Expression Assertions](094-check-positions-with-regular-expression-assertions.md) | [Control Repetition with Quantifiers](096-control-repetition-with-quantifiers.md) |
## References

- [Groups and backreferences](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Groups_and_backreferences)
