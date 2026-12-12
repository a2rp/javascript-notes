# Chapter 067 - Create Arrays Safely

| Previous | Next |
| --- | --- |
| [Store Ordered Data in JavaScript Arrays](066-store-ordered-data-in-javascript-arrays.md) | [Change Arrays with Common Methods](068-change-arrays-with-common-methods.md) |

Array literals are the clearest way to create arrays with known values. The Array constructor has special behavior when called with a single number, so beginners should understand the difference.

## Prefer array literals

~~~js
const names = ["Ari", "Mina"];
const emptyList = [];
const oneNumber = [5];

console.log(names.length); // 2
console.log(emptyList.length); // 0
console.log(oneNumber[0]); // 5
~~~

## Array constructor behavior

~~~js
const values = new Array("Ari", "Mina");
console.log(values); // ["Ari", "Mina"]
~~~

When passed one number, the constructor creates an array with that length and empty slots:

~~~js
const slots = new Array(3);
console.log(slots.length); // 3
console.log(slots[0]); // undefined
~~~

This can be surprising. It is not the same as an array containing the number 3:

~~~js
const oneValue = [3];
console.log(oneValue.length); // 1
console.log(oneValue[0]); // 3
~~~

## Create from an iterable

Array.from creates an array from an iterable or array-like value:

~~~js
const letters = Array.from("code");
console.log(letters); // ["c", "o", "d", "e"]
~~~

It can also map each item while creating the array:

~~~js
const doubled = Array.from([1, 2, 3], (number) => number * 2);
console.log(doubled); // [2, 4, 6]
~~~

## Fill values deliberately

~~~js
const blanks = Array(3).fill("");
console.log(blanks); // ["", "", ""]
~~~

Be careful when filling with an object: each slot receives the same object reference.

~~~js
const shared = Array(2).fill({ active: false });
shared[0].active = true;
console.log(shared[1].active); // true
~~~

Create separate objects when each entry should be independent:

~~~js
const independent = Array.from({ length: 2 }, () => ({ active: false }));
independent[0].active = true;
console.log(independent[1].active); // false
~~~

## Exercises with solutions

### Exercise 1

Make an array containing exactly one number, 8.

~~~js
const single = [8];
console.log(single.length); // 1
~~~

### Exercise 2

Convert the word "map" into an array of letters.

~~~js
const chars = Array.from("map");
console.log(chars); // ["m", "a", "p"]
~~~

## Coding challenge - Create three independent records

Create three separate status objects and update only the first:

~~~js
const records = Array.from({ length: 3 }, () => ({ done: false }));
records[0].done = true;

console.log(records[0].done); // true
console.log(records[1].done); // false
~~~

## Key takeaways

- Prefer array literals for ordinary array creation.
- new Array(3) creates three empty slots, while [3] contains one value.
- Array.from converts iterables and can transform values.
- Avoid filling arrays with one shared mutable object when entries should be independent.

| Previous | Next |
| --- | --- |
| [Store Ordered Data in JavaScript Arrays](066-store-ordered-data-in-javascript-arrays.md) | [Change Arrays with Common Methods](068-change-arrays-with-common-methods.md) |
## References

- [Array() constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Array)
