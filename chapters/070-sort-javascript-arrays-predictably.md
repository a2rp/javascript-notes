# Chapter 070 - Sort JavaScript Arrays Predictably

| Previous | Next |
| --- | --- |
| [Find Values in JavaScript Arrays](069-find-values-in-javascript-arrays.md) | [Process Arrays with Iteration Methods](071-process-arrays-with-iteration-methods.md) |

Array sorting needs care because sort changes the original array and, by default, compares values as strings.

## Sort text

~~~js
const names = ["Zoe", "Ari", "Mina"];
names.sort();
console.log(names); // ["Ari", "Mina", "Zoe"]

names.reverse();
console.log(names); // reverse current order
~~~

sort and reverse mutate the array. Make a copy first if the original order matters.

## Sort numbers with a comparator

~~~js
const values = [40, 5, 100, 25];
values.sort((a, b) => a - b);
console.log(values); // [5, 25, 40, 100]

values.sort((a, b) => b - a);
console.log(values); // [100, 40, 25, 5]
~~~

The comparator returns a negative value when a should come before b, zero when their order is equivalent, and a positive value when b should come first.

## Sort objects by a property

~~~js
const learners = [
    { name: "Mina", score: 8 },
    { name: "Ari", score: 10 },
];

learners.sort((a, b) => b.score - a.score);
console.log(learners[0].name); // Ari
~~~

## Use locale-aware text sorting

~~~js
const labels = ["Ångström", "Apple", "Zulu"];
labels.sort((a, b) => a.localeCompare(b, "en"));
console.log(labels);
~~~

## Return a sorted copy

toSorted returns a sorted copy on runtimes that support it:

~~~js
const original = [3, 1, 2];
const sortedCopy = original.toSorted((a, b) => a - b);
console.log(sortedCopy); // [1, 2, 3]
console.log(original); // [3, 1, 2]
~~~

Alternatively, copy with spread and sort the copy.

## Exercises with solutions

### Exercise 1

Sort these numbers from smallest to largest.

~~~js
const numbers = [9, 2, 11];
numbers.sort((a, b) => a - b);
console.log(numbers); // [2, 9, 11]
~~~

### Exercise 2

Sort products by price, cheapest first.

~~~js
const products = [{ price: 30 }, { price: 12 }, { price: 20 }];
products.sort((a, b) => a.price - b.price);
console.log(products.map((product) => product.price)); // [12, 20, 30]
~~~

## Coding challenge - Rank the results

Create a descending score ranking without modifying the source list:

~~~js
const scores = [72, 95, 81];
const ranking = [...scores].sort((a, b) => b - a);
console.log(ranking); // [95, 81, 72]
console.log(scores); // [72, 95, 81]
~~~

## Key takeaways

- Default sort compares values as strings.
- Provide a comparator for numeric or custom ordering.
- sort and reverse mutate their array.
- Use toSorted or a copy when you need a new sorted array.

| Previous | Next |
| --- | --- |
| [Find Values in JavaScript Arrays](069-find-values-in-javascript-arrays.md) | [Process Arrays with Iteration Methods](071-process-arrays-with-iteration-methods.md) |
## References

- [Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
