# Chapter 168 - Parse JSON into JavaScript Values

| Previous | Next |
| --- | --- |
| [Choose Valid JSON Value Types](167-choose-valid-json-value-types.md) | [Convert JavaScript Values to JSON Text](169-convert-javascript-values-to-json-text.md) |

`JSON.parse(text)` converts valid JSON text into a JavaScript value. The result can be an object, array, string, number, boolean, or `null`.

## Parse objects and arrays

~~~js
const personText = '{"name":"Lena","age":28}';
const person = JSON.parse(personText);
console.log(person.name);

const colors = JSON.parse('["blue", "gold"]');
console.log(colors[0]);
~~~

Only parse actual JSON text. Do not use `JSON.parse()` on an object that is already a JavaScript value, or parse the result a second time.

## Handle malformed text

Invalid JSON causes a `SyntaxError`. When input may be malformed, catch the error and show a useful fallback.

~~~js
function parseSettings(text) {
    try {
        return JSON.parse(text);
    } catch {
        return { theme: "light" };
    }
}
~~~

## Transform while parsing

The optional reviver runs for parsed properties and can convert chosen values. Return the original value for fields you do not change.

~~~js
const text = '{"name":"Lena","joined":"2026-05-10"}';
const member = JSON.parse(text, (key, value) => {
    if (key === "joined") return new Date(value);
    return value;
});
~~~

Parsing does not make data trustworthy. Check the shape and type of data received from outside your program.

## Exercises with answers

1. **What does `JSON.parse()` accept?** JSON text.
2. **What error is thrown for invalid JSON?** A `SyntaxError`.
3. **What does a reviver do?** It can transform or omit values while parsing.

### Coding challenge with solution

Parse a JSON array of scores safely and calculate its total.

~~~js
const scoreText = "[8, 10, 7]";
let scores;

try {
    scores = JSON.parse(scoreText);
} catch {
    scores = [];
}

const total = Array.isArray(scores) && scores.every(Number.isFinite)
    ? scores.reduce((sum, score) => sum + score, 0)
    : 0;
console.log(total); // 25
~~~

| Previous | Next |
| --- | --- |
| [Choose Valid JSON Value Types](167-choose-valid-json-value-types.md) | [Convert JavaScript Values to JSON Text](169-convert-javascript-values-to-json-text.md) |
## References

- [JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)
