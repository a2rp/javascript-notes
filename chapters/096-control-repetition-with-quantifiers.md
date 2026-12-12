# Chapter 096 - Control Repetition with Quantifiers

| Previous | Next |
| --- | --- |
| [Group Parts of a Regular Expression](095-group-parts-of-a-regular-expression.md) | [Build Practical Regular Expression Patterns](097-build-practical-regular-expression-patterns.md) |

Quantifiers specify how many times the previous character, class, or group can repeat.

## Common quantifiers

~~~js
console.log(/colou?r/.test("color")); // true, u appears zero or one time
console.log(/ha*/.test("h")); // true, a appears zero or more times
console.log(/ha+/.test("ha")); // true, a appears one or more times
console.log(/\d{4}/.test("year 2025")); // four digits
~~~

Range quantifiers express a minimum and optional maximum:

~~~js
console.log(/\d{2,4}/.test("id 123")); // 2 through 4 digits
console.log(/[a-z]{3,}/i.test("code")); // at least 3 letters
~~~

## Greedy matching

Quantifiers are greedy by default. They match as much as possible while allowing the full pattern to succeed:

~~~js
const text = "<b>one</b><b>two</b>";
console.log(text.match(/<b>.*<\/b>/)[0]); // spans from first opening to last closing tag
~~~

## Lazy matching

Add ? after a quantifier to make it prefer the shortest match that works:

~~~js
console.log(text.match(/<b>.*?<\/b>/g)); // ["<b>one</b>", "<b>two</b>"]
~~~

## Bound the input when possible

~~~js
const code = /^[A-Z]{2}\d{3}$/;
console.log(code.test("AB123")); // true
console.log(code.test("AB1234")); // false
~~~

Specific limits are often clearer and safer than unrestricted repetition.

## Exercises with solutions

### Exercise 1

Require exactly five digits.

~~~js
console.log(/^\d{5}$/.test("12345")); // true
~~~

### Exercise 2

Allow an optional plus sign before a number.

~~~js
console.log(/^\+?\d+$/.test("+42")); // true
console.log(/^\+?\d+$/.test("42")); // true
~~~

## Coding challenge - Split a simple tag list

Extract each text enclosed by a pair of square brackets:

~~~js
const input = "[alpha] [beta]";
console.log(input.match(/\[[^\]]+\]/g)); // ["[alpha]", "[beta]"]
~~~

## Key takeaways

- *, +, and ? represent common repetition counts.
- Braces set exact or ranged repetition.
- Quantifiers are greedy unless made lazy with ?.
- Bound repetition when possible for readable and predictable patterns.

| Previous | Next |
| --- | --- |
| [Group Parts of a Regular Expression](095-group-parts-of-a-regular-expression.md) | [Build Practical Regular Expression Patterns](097-build-practical-regular-expression-patterns.md) |
## References

- [Quantifiers](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Quantifiers)
