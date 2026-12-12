# Chapter 101 - Recognize JavaScript Primitive Values

| Previous | Next |
| --- | --- |
| [Understand JavaScript Data Types](100-understand-javascript-data-types.md) | [Work with JavaScript Objects](102-work-with-javascript-objects.md) |

Primitive values are the basic, non-object values in JavaScript. They are immutable and compared by value.

## The primitive types

~~~js
const text = "hello";         // string
const count = 3;               // number
const largeCount = 9007199254740993n; // bigint
const available = true;        // boolean
const absent = null;           // null
let notSet;                    // undefined
const key = Symbol("key");     // symbol
~~~

JavaScript has one number type for ordinary integers and decimals. BigInt represents integers too large for the safe integer range of Number. A BigInt literal ends in `n`.

~~~js
console.log(0.1 + 0.2); // 0.30000000000000004
console.log(5n + 2n); // 7n
~~~

BigInt and Number cannot be mixed directly in arithmetic. Convert deliberately when the values are compatible.

## Immutable values and comparisons

~~~js
let word = "cat";
word.toUpperCase();
console.log(word); // "cat"

console.log(5 === 5); // true
console.log("5" === 5); // false
~~~

Methods that appear to update a primitive return a new value. Strict equality compares both value and type for primitives.

## null and undefined

`undefined` commonly means a value was not assigned or a property is absent. `null` is a value that code can use to represent an intentional absence.

~~~js
const profile = { nickname: null };
console.log(profile.nickname); // null
console.log(profile.website); // undefined
~~~

## Exercises

1. Name all seven primitive types.
2. Why does `"5" === 5` produce false?
3. What is the difference between `null` and an unassigned variable?

### Coding challenge

Create an object with one field for each primitive type, then print each value and its type.

~~~js
const values = ["ready", 12, 12n, false, null, undefined, Symbol("id")];

for (const value of values) {
    console.log(value, typeof value);
}
~~~

`typeof null` is the historical exception that reports `"object"`; a later chapter covers the `typeof` operator in detail.

| Previous | Next |
| --- | --- |
| [Understand JavaScript Data Types](100-understand-javascript-data-types.md) | [Work with JavaScript Objects](102-work-with-javascript-objects.md) |
## References

- [Primitive](https://developer.mozilla.org/en-US/docs/Glossary/Primitive)
