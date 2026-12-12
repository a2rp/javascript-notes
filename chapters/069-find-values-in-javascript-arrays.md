# Chapter 069 - Find Values in JavaScript Arrays

| Previous | Next |
| --- | --- |
| [Change Arrays with Common Methods](068-change-arrays-with-common-methods.md) | [Sort JavaScript Arrays Predictably](070-sort-javascript-arrays-predictably.md) |

Array search methods answer different questions: whether a value exists, where it appears, or which item matches a condition.

## Check whether a value exists

~~~js
const tools = ["editor", "browser", "terminal"];

console.log(tools.includes("browser")); // true
console.log(tools.includes("printer")); // false
~~~

includes uses strict equality for primitive values.

## Find an index

~~~js
const scores = [4, 7, 7, 9];

console.log(scores.indexOf(7)); // 1
console.log(scores.lastIndexOf(7)); // 2
console.log(scores.indexOf(3)); // -1, not found
~~~

Use includes when you need a yes or no. Use indexOf when the position matters.

## Find an item by a condition

~~~js
const learners = [
    { name: "Ari", score: 7 },
    { name: "Mina", score: 10 },
];

const topLearner = learners.find((learner) => learner.score >= 9);
console.log(topLearner.name); // Mina
~~~

find returns the first matching item or undefined. findIndex returns its position or -1:

~~~js
const index = learners.findIndex((learner) => learner.name === "Mina");
console.log(index); // 1
~~~

## Check all or any items

~~~js
const numbers = [2, 4, 6];
console.log(numbers.every((number) => number % 2 === 0)); // true
console.log(numbers.some((number) => number > 5)); // true
~~~

every checks whether all items pass. some checks whether at least one passes.

## Object identity in searches

Two separate object literals with the same properties are still different objects:

~~~js
const target = { id: 1 };
const records = [{ id: 1 }];

console.log(records.includes(target)); // false
console.log(records.find((record) => record.id === target.id)); // matching object
~~~

For objects, search by a property that identifies the record.

## Exercises with solutions

### Exercise 1

Check whether the word "blue" is in the array.

~~~js
const colors = ["red", "blue", "green"];
console.log(colors.includes("blue")); // true
~~~

### Exercise 2

Find the first number above 10.

~~~js
const values = [3, 8, 12, 15];
console.log(values.find((value) => value > 10)); // 12
~~~

## Coding challenge - Locate an available book

Find and report the first book with available copies:

~~~js
const books = [
    { title: "Quiet Code", copies: 0 },
    { title: "Bright Logic", copies: 2 },
];

const available = books.find((book) => book.copies > 0);
console.log(available.title); // Bright Logic
~~~

## Key takeaways

- includes checks for a value, while indexOf returns a position.
- find returns the first matching item and findIndex returns its index.
- every and some test conditions across an array.
- Search for objects using a meaningful property rather than a separate object literal.

| Previous | Next |
| --- | --- |
| [Change Arrays with Common Methods](068-change-arrays-with-common-methods.md) | [Sort JavaScript Arrays Predictably](070-sort-javascript-arrays-predictably.md) |
## References

- [Array.prototype.find()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find)
