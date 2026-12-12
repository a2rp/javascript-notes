# Chapter 105 - Understand Undefined Values

| Previous | Next |
| --- | --- |
| [Check Values with the typeof Operator](104-check-values-with-the-typeof-operator.md) | [Work Safely with NaN](106-work-safely-with-nan.md) |

`undefined` is a primitive value that commonly represents a value that has not been provided. JavaScript uses it in several everyday situations.

## Where undefined appears

~~~js
let status;
console.log(status); // undefined

const user = { name: "Ira" };
console.log(user.email); // undefined

function findItem() {}
console.log(findItem()); // undefined
~~~

An omitted function argument also receives the value `undefined`.

~~~js
function greet(name) {
    return `Hello, ${name}`;
}

console.log(greet()); // "Hello, undefined"
~~~

## Check for undefined

Use strict equality for a direct check. The `in` operator can tell whether an object has a property even when the property's value is undefined.

~~~js
const data = { result: undefined };

console.log(data.result === undefined); // true
console.log("result" in data); // true
console.log("missing" in data); // false
~~~

When deciding whether to use a default for only missing or undefined values, use `??`:

~~~js
const displayName = data.name ?? "Guest";
~~~

Unlike `||`, nullish coalescing keeps valid falsy values such as `0` and an empty string.

## undefined and null

Use `undefined` to describe an unassigned or absent value produced by JavaScript. Use `null` when your program intentionally represents an empty value.

~~~js
let selectedRoom = null; // intentionally no room selected yet
~~~

## Exercises

1. What does a function return when it has no `return` statement?
2. How can you tell whether an object has a property whose value is undefined?
3. What value does a missing function argument receive?

### Coding challenge

Write a function that uses a fallback label only when the supplied value is null or undefined.

~~~js
function labelOrDefault(label) {
    return label ?? "Untitled";
}

console.log(labelOrDefault(undefined)); // "Untitled"
console.log(labelOrDefault("")); // ""
console.log(labelOrDefault(0)); // 0
~~~

| Previous | Next |
| --- | --- |
| [Check Values with the typeof Operator](104-check-values-with-the-typeof-operator.md) | [Work Safely with NaN](106-work-safely-with-nan.md) |
## References

- [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)
