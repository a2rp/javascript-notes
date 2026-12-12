# Chapter 104 - Check Values with the typeof Operator

| Previous | Next |
| --- | --- |
| [Create Unique Symbol Values](103-create-unique-symbol-values.md) | [Understand Undefined Values](105-understand-undefined-values.md) |

The `typeof` operator returns a string describing the type category of a value. It is useful for simple checks, but several historical behaviors need care.

## Common results

~~~js
console.log(typeof "hello"); // "string"
console.log(typeof 12); // "number"
console.log(typeof 12n); // "bigint"
console.log(typeof true); // "boolean"
console.log(typeof Symbol("key")); // "symbol"
console.log(typeof undefined); // "undefined"
console.log(typeof function () {}); // "function"
~~~

## Objects, null, and arrays

~~~js
console.log(typeof { ready: true }); // "object"
console.log(typeof [1, 2]); // "object"
console.log(typeof null); // "object"
~~~

`typeof null` is a longstanding language quirk. To distinguish arrays from other objects, use `Array.isArray()`.

~~~js
console.log(Array.isArray([1, 2])); // true
console.log(Array.isArray({ length: 2 })); // false
~~~

For more detailed object checks, use `instanceof` when prototype relationships are relevant.

## Undeclared names

`typeof` can be used on an undeclared identifier without throwing, which can help check optional globals. Accessing an undeclared name in most other ways throws a `ReferenceError`.

~~~js
console.log(typeof optionalFeature); // "undefined" if it was never declared
~~~

For variables that were declared but not assigned, `typeof` also returns `"undefined"`.

## Exercises

1. What does `typeof []` return?
2. Write a check that distinguishes arrays from plain objects.
3. Why should `typeof value === "object"` not be used alone to identify objects?

### Coding challenge

Write a function that reports a useful label for arrays, null, and other values.

~~~js
function describeType(value) {
    if (value === null) return "null";
    if (Array.isArray(value)) return "array";
    return typeof value;
}

console.log(describeType(null)); // null
console.log(describeType([3])); // array
console.log(describeType(3)); // number
~~~

| Previous | Next |
| --- | --- |
| [Create Unique Symbol Values](103-create-unique-symbol-values.md) | [Understand Undefined Values](105-understand-undefined-values.md) |
## References

- [typeof operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof)
