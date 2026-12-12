# Chapter 111 - Unpack Values with Destructuring

| Previous | Next |
| --- | --- |
| [Convert Values Explicitly](110-convert-values-explicitly.md) | [Handle Runtime Errors with try and catch](112-handle-runtime-errors-with-try-and-catch.md) |

Destructuring assigns values from arrays or properties from objects to variables. It keeps code concise when several related values are needed.

## Destructure an array

~~~js
const coordinates = [12, 8];
const [x, y] = coordinates;
console.log(x, y); // 12 8
~~~

Skip an item with an empty position, and use a default for a missing value.

~~~js
const colors = ["red", "green", "blue"];
const [primary, , accent = "white"] = colors;
console.log(primary, accent); // red blue
~~~

Array destructuring can swap variables:

~~~js
let first = "north";
let second = "south";
[first, second] = [second, first];
~~~

## Destructure an object

~~~js
const member = { name: "Noor", role: "editor" };
const { name, role } = member;
console.log(name, role);
~~~

Rename a local variable with a colon and add a default with `=`.

~~~js
const settings = { theme: "dark" };
const { theme: colorMode, density = "comfortable" } = settings;
console.log(colorMode, density);
~~~

Defaults apply when a property is missing or undefined, not when it is null.

## Nested values and function parameters

~~~js
const response = { data: { title: "Morning Walk" } };
const { data: { title } } = response;
~~~

Destructured parameters can document the data a function uses:

~~~js
function createLabel({ name, category = "general" }) {
    return `${name} - ${category}`;
}

console.log(createLabel({ name: "Notebook" }));
~~~

The function expects an object argument. Passing `undefined` would throw unless the parameter itself has a default object.

## Rest in destructuring

~~~js
const [head, ...tail] = ["a", "b", "c"];
const { id, ...details } = { id: 7, name: "Map", pages: 4 };
~~~

The rest element collects remaining values. In arrays it must be last. Object rest gathers enumerable own properties that were not selected.

## Exercises

1. Destructure the first and third values from `["a", "b", "c"]`.
2. Rename the `email` property to a local variable called `contact`.
3. Give an object property a default value when it is missing.

### Coding challenge

Write a function that accepts a product object and returns a short line with a default category.

~~~js
function describeProduct({ name, price, category = "uncategorized" }) {
    return `${name} costs $${price} (${category})`;
}

console.log(describeProduct({ name: "Mug", price: 8 }));
// Mug costs $8 (uncategorized)
~~~

| Previous | Next |
| --- | --- |
| [Convert Values Explicitly](110-convert-values-explicitly.md) | [Handle Runtime Errors with try and catch](112-handle-runtime-errors-with-try-and-catch.md) |
## References

- [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring)
