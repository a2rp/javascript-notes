# Chapter 078 - Review JavaScript Set Tools

| Previous | Next |
| --- | --- |
| [Use WeakSets for Object Membership](077-use-weaksets-for-object-membership.md) | [Store Keyed Data in JavaScript Maps](079-store-keyed-data-in-javascript-maps.md) |

Set is a collection of unique values. WeakSet is a specialized collection for object membership when iteration is not required.

## Set essentials

~~~js
const topics = new Set(["arrays", "objects", "arrays"]);
topics.add("maps");

console.log(topics.size); // 3
console.log(topics.has("objects")); // true
topics.delete("objects");
console.log([...topics]); // ["arrays", "maps"]
~~~

Set preserves insertion order and prevents duplicate values.

## Set operations

~~~js
const a = new Set([1, 2, 3]);
const b = new Set([3, 4]);

const union = new Set([...a, ...b]);
const intersection = [...a].filter((value) => b.has(value));
const difference = [...a].filter((value) => !b.has(value));

console.log([...union]); // [1, 2, 3, 4]
console.log(intersection); // [3]
console.log(difference); // [1, 2]
~~~

## Set or WeakSet?

Choose Set when you need to store primitives, count entries, iterate, or convert values to an array. Choose WeakSet when the entries are objects and you only need to test membership.

## Exercises with solutions

### Exercise 1

Remove duplicates from the supplied list.

~~~js
const names = ["Ari", "Mina", "Ari"];
console.log([...new Set(names)]); // ["Ari", "Mina"]
~~~

### Exercise 2

Find values that appear in both sets.

~~~js
const left = new Set(["x", "y"]);
const right = new Set(["y", "z"]);
console.log([...left].filter((value) => right.has(value))); // ["y"]
~~~

## Coding challenge - Build a unique reading queue

Combine requested lessons and recently opened lessons without repeats:

~~~js
const requested = ["dates", "arrays"];
const recent = ["arrays", "sets"];
const queue = [...new Set([...requested, ...recent])];
console.log(queue); // ["dates", "arrays", "sets"]
~~~

## Key takeaways

- Set is an iterable collection of unique values.
- add, has, delete, clear, and size cover common Set operations.
- Set logic can express union, intersection, and difference.
- WeakSet is for object membership without enumeration.

| Previous | Next |
| --- | --- |
| [Use WeakSets for Object Membership](077-use-weaksets-for-object-membership.md) | [Store Keyed Data in JavaScript Maps](079-store-keyed-data-in-javascript-maps.md) |
## References

- [Set reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
