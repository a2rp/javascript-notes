# Chapter 092 - Match Character Classes

| Previous | Next |
| --- | --- |
| [Choose Regular Expression Flags](091-choose-regular-expression-flags.md) | [Use Regular Expression Metacharacters](093-use-regular-expression-metacharacters.md) |

Character classes describe which character may appear at one position in a match. A class in square brackets matches one character from its set.

## Build a set of allowed characters

~~~js
console.log(/[aeiou]/.test("sky")); // false
console.log(/[aeiou]/.test("stay")); // true
console.log(/[A-Z]/.test("Code")); // true
console.log(/[0-5]/.test("8")); // false
~~~

Ranges use a hyphen between the endpoints. The range matches one character, not a whole word.

## Negate a character class

Place ^ immediately after the opening bracket to match a character outside the set:

~~~js
console.log(/[^0-9]/.test("A")); // true
console.log(/[^0-9]/.test("7")); // false
~~~

## Shorthand classes

~~~js
console.log(/\d/.test("8")); // digit
console.log(/\w/.test("A")); // common word character
console.log(/\s/.test(" ")); // whitespace
~~~

Their common opposites are uppercase: \D for non-digit, \W for non-word, and \S for non-whitespace.

## Match repeated classes

~~~js
console.log(/\d\d\d/.test("code 482")); // true
console.log(/[A-Z][a-z]+/.test("Mina")); // true
~~~

Character classes describe one position. Quantifiers in a later chapter control repetition.

## Unicode letters

For general-language letters, use Unicode property escapes with the u flag:

~~~js
console.log(/^\p{L}+$/u.test("Mina")); // true
console.log(/^\p{L}+$/u.test("Élodie")); // true
~~~

## Exercises with solutions

### Exercise 1

Check whether a string contains a digit.

~~~js
console.log(/\d/.test("room 4")); // true
~~~

### Exercise 2

Check whether a character is not a lowercase English letter.

~~~js
console.log(/[^a-z]/.test("A")); // true
~~~

## Coding challenge - Validate a simple code

Require exactly one uppercase letter followed by two digits:

~~~js
const codePattern = /^[A-Z]\d\d$/;
console.log(codePattern.test("R42")); // true
console.log(codePattern.test("r42")); // false
~~~

## Key takeaways

- Square brackets define a set or range for one character.
- A leading ^ inside brackets negates the set.
- \d, \w, and \s are useful shorthand classes.
- Unicode property escapes can match letters beyond the basic Latin alphabet.

| Previous | Next |
| --- | --- |
| [Choose Regular Expression Flags](091-choose-regular-expression-flags.md) | [Use Regular Expression Metacharacters](093-use-regular-expression-metacharacters.md) |
## References

- [Character classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Character_classes)
