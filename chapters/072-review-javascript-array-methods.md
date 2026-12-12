# Chapter 072 - Review JavaScript Array Methods

| Previous | Next |
| --- | --- |
| [Process Arrays with Iteration Methods](071-process-arrays-with-iteration-methods.md) | [Use const with JavaScript Arrays](073-use-const-with-javascript-arrays.md) |

Array methods provide common ways to inspect, change, search, sort, and transform ordered data. This review groups them by purpose.

## Add or remove items

~~~js
const list = ["b"];
list.push("c");
list.unshift("a");
const last = list.pop();
const first = list.shift();
console.log(first, last); // a c
~~~

These methods mutate the array. splice also changes an array at a chosen position.

## Copy or combine

~~~js
const values = [1, 2, 3];
const middle = values.slice(1);
const combined = values.concat([4, 5]);
console.log(middle); // [2, 3]
console.log(combined); // [1, 2, 3, 4, 5]
~~~

## Search and test

~~~js
const scores = [5, 8, 10];
console.log(scores.includes(8)); // true
console.log(scores.indexOf(10)); // 2
console.log(scores.find((score) => score > 8)); // 10
console.log(scores.some((score) => score < 0)); // false
console.log(scores.every((score) => score > 0)); // true
~~~

## Transform and aggregate

~~~js
const costs = [4, 6, 8];
const doubled = costs.map((cost) => cost * 2);
const larger = costs.filter((cost) => cost >= 6);
const total = costs.reduce((sum, cost) => sum + cost, 0);
console.log(doubled, larger, total);
~~~

## Mutating and non-mutating methods

Methods such as sort, reverse, push, pop, shift, unshift, and splice change the original. Methods such as map, filter, slice, concat, and toSorted return a result without changing the original array.

~~~js
const original = [3, 1, 2];
const sorted = original.toSorted((a, b) => a - b);
console.log(original); // [3, 1, 2]
console.log(sorted); // [1, 2, 3]
~~~

## Exercises with solutions

### Exercise 1

Create a new array containing the squares of the values.

~~~js
const numbers = [2, 3, 4];
console.log(numbers.map((number) => number ** 2)); // [4, 9, 16]
~~~

### Exercise 2

Add 9, then remove and print the final item.

~~~js
const values = [6, 7];
values.push(9);
console.log(values.pop()); // 9
~~~

## Coding challenge - Clean and total scores

Keep only positive scores, sort them ascending, and calculate their total:

~~~js
const input = [12, -2, 7, 0, 9];
const positive = input.filter((score) => score > 0);
const ordered = positive.toSorted((a, b) => a - b);
const total = ordered.reduce((sum, score) => sum + score, 0);

console.log(ordered); // [7, 9, 12]
console.log(total); // 28
~~~

## Key takeaways

- Choose methods based on whether you need mutation, a new array, a search result, or one aggregate.
- Array callbacks receive each value and can also receive its index and source array.
- Use a non-mutating method or copy when preserving the original is important.

| Previous | Next |
| --- | --- |
| [Process Arrays with Iteration Methods](071-process-arrays-with-iteration-methods.md) | [Use const with JavaScript Arrays](073-use-const-with-javascript-arrays.md) |
## References

- [Array reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
