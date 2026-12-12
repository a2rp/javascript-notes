# Chapter 097 - Build Practical Regular Expression Patterns

| Previous | Next |
| --- | --- |
| [Control Repetition with Quantifiers](096-control-repetition-with-quantifiers.md) | [Create Regular Expression Objects](098-create-regular-expression-objects.md) |

Useful patterns combine anchors, character classes, groups, and quantifiers. Start with a clear rule, build a small expression, then test both valid and invalid examples.

## Validate a simple identifier

~~~js
const identifier = /^[A-Za-z_][A-Za-z0-9_]*$/;
console.log(identifier.test("user_name2")); // true
console.log(identifier.test("2user")); // false
~~~

## Validate a short code

~~~js
const productCode = /^[A-Z]{2}-\d{4}$/;
console.log(productCode.test("AB-2048")); // true
console.log(productCode.test("ab-2048")); // false
~~~

## Find words and numbers

~~~js
const message = "Ship 3 boxes to room 24";
console.log(message.match(/\d+/g)); // ["3", "24"]
console.log(message.match(/\broom\b/i)[0]); // room
~~~

## Replace repeated whitespace

~~~js
const messy = "too    many   spaces";
const clean = messy.replace(/\s+/g, " ");
console.log(clean); // too many spaces
~~~

## Keep validation rules realistic

A small email-like expression can catch obvious typos, but email address syntax and deliverability are more complex. For real forms, use input type email, reasonable checks, and confirmation workflows instead of claiming a short regex proves an address exists.

~~~js
const emailShape = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
console.log(emailShape.test("person@example.com")); // true
~~~

## Avoid excessive backtracking

Nested, overlapping repetitions can make patterns slow on long input. Prefer bounded repetition, simple alternatives, and input length limits when processing untrusted text.

## Exercises with solutions

### Exercise 1

Check for a three-letter uppercase country code.

~~~js
console.log(/^[A-Z]{3}$/.test("IND")); // true
~~~

### Exercise 2

Replace every run of tabs or spaces with one space.

~~~js
console.log("a\t  b".replace(/[ \t]+/g, " ")); // a b
~~~

## Coding challenge - Check a library card code

Require LIB, a dash, and six digits:

~~~js
const cardCode = /^LIB-\d{6}$/;
console.log(cardCode.test("LIB-123456")); // true
console.log(cardCode.test("LIB-12345")); // false
~~~

## Key takeaways

- Translate a concrete rule into anchors, classes, groups, and quantifiers.
- Test expected matches and near-miss inputs.
- Treat simple validation patterns as filters, not proof of real-world validity.
- Keep expressions readable and bounded for untrusted input.

| Previous | Next |
| --- | --- |
| [Control Repetition with Quantifiers](096-control-repetition-with-quantifiers.md) | [Create Regular Expression Objects](098-create-regular-expression-objects.md) |
## References

- [Regular expression examples](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions/Cheatsheet)
