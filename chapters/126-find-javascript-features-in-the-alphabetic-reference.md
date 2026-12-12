# Chapter 126 - Find JavaScript Features in the Alphabetic Reference

| Previous | Next |
| --- | --- |
| [Improve JavaScript Performance Thoughtfully](125-improve-javascript-performance-thoughtfully.md) | [Navigate the JavaScript Statements Reference](127-navigate-the-javascript-statements-reference.md) |

A language reference helps you look up a feature when you know its name but need details about its behavior, arguments, or return value. An alphabetic reference organizes JavaScript terms so you can find an entry directly.

## Search by the name you know

If you need the behavior of `Array.isArray()`, look for that method name. If you need a statement, search for `switch`, `return`, or `try`. An entry typically describes what the feature does and may link to examples or related concepts.

~~~js
console.log(Array.isArray([1, 2])); // true
console.log("hello".includes("ell")); // true
~~~

Look up unfamiliar details instead of guessing. Check whether a method mutates its input, what it returns, and whether it supports the values your code uses.

## Tell similar entries apart

JavaScript names can be similar. For example, `Array.prototype.map()` transforms each array item and returns a new array, while `Map` is a collection that stores key-value pairs.

~~~js
const doubled = [2, 3].map((value) => value * 2);

const settings = new Map();
settings.set("theme", "dark");
~~~

Use the entry description and examples to confirm you have the right feature.

## Use examples to verify understanding

After reading a reference entry, try a tiny example with a normal case and an edge case. This helps distinguish what a feature guarantees from what a particular example happens to show.

~~~js
console.log("  note  ".trim()); // "note"
console.log("".trim()); // ""
~~~

## Exercises with answers

1. **You remember a method is called `includes` but forgot its return type. What should you check?**

   Open the entry for the relevant type, such as `String.prototype.includes()` or `Array.prototype.includes()`, and inspect its return value and examples.

2. **Why check whether a method mutates an array?**

   Mutation changes the original array and can affect other code that uses it.

3. **How can you tell `Map` apart from `Array.prototype.map()`?**

   `Map` is a key-value collection. The array `map()` method transforms array items and returns a new array.

### Coding challenge with solution

Use the array `map()` method to convert a list of minute values into seconds, then verify the result.

~~~js
const minutes = [1, 5, 12];
const seconds = minutes.map((value) => value * 60);

console.log(seconds); // [60, 300, 720]
~~~

| Previous | Next |
| --- | --- |
| [Improve JavaScript Performance Thoughtfully](125-improve-javascript-performance-thoughtfully.md) | [Navigate the JavaScript Statements Reference](127-navigate-the-javascript-statements-reference.md) |
## References

- [JavaScript reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)
