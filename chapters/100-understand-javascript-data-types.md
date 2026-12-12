# Chapter 100 - Understand JavaScript Data Types

| Previous | Next |
| --- | --- |
| [Use Regular Expression Search Methods](099-use-regular-expression-search-methods.md) | [Recognize JavaScript Primitive Values](101-recognize-javascript-primitive-values.md) |

Every JavaScript value has a type. A value's type affects which operations make sense and how JavaScript handles that value.

## Values have types

~~~js
const title = "Field Notes";
const pageCount = 12;
const isPublished = true;
const emptyValue = null;
const missingValue = undefined;
const tags = ["web", "design"];
const entry = { title: "Field Notes", pageCount: 12 };
~~~

The examples include strings, numbers, booleans, null, undefined, arrays, and objects. Functions are values too.

~~~js
const greet = (name) => `Hello, ${name}`;
console.log(typeof greet); // "function"
~~~

## Primitive and object values

JavaScript values are grouped broadly into primitives and objects. Strings, numbers, bigints, booleans, symbols, undefined, and null are primitive values. Objects include ordinary objects, arrays, dates, maps, sets, and functions.

~~~js
const score = 18; // primitive number
const scores = [18, 21]; // object: an array
~~~

Primitive values are immutable. An operation creates a new value rather than changing the existing primitive. Objects can be changed through their properties.

~~~js
let label = "draft";
label.toUpperCase();
console.log(label); // "draft"

const settings = { theme: "light" };
settings.theme = "dark";
console.log(settings.theme); // "dark"
~~~

## Types affect operations

~~~js
console.log(4 + 5); // 9
console.log("4" + 5); // "45"
console.log("4" * 5); // 20
~~~

The plus operator can add numbers or join strings. Other operators may convert numeric text to a number. Prefer explicit conversions when the intended type is not obvious.

## Exercises

1. Identify the type category of `"blue"`, `7`, `false`, `null`, `[1, 2]`, and `{ ready: true }`.
2. Predict the result of `"8" + 2` and `"8" - 2`.
3. Explain why changing an object's property differs from calling `toUpperCase()` on a string.

### Coding challenge

Create a small inventory record and print the type of each field.

~~~js
const item = {
    name: "Notebook",
    quantity: 4,
    inStock: true,
    labels: ["paper", "office"],
};

for (const [key, value] of Object.entries(item)) {
    console.log(`${key}: ${typeof value}`);
}
~~~

The `labels` field reports `object` because arrays are objects in JavaScript.

| Previous | Next |
| --- | --- |
| [Use Regular Expression Search Methods](099-use-regular-expression-search-methods.md) | [Recognize JavaScript Primitive Values](101-recognize-javascript-primitive-values.md) |
## References

- [JavaScript data types and data structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Data_structures)
