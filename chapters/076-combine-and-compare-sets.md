# Chapter 076 - Combine and Compare Sets

| Previous | Next |
| --- | --- |
| [Use JavaScript Set Methods](075-use-javascript-set-methods.md) | [Use WeakSets for Object Membership](077-use-weaksets-for-object-membership.md) |

Set logic answers questions about membership across collections. A union combines values, an intersection keeps shared values, a difference keeps values from one side only, and a symmetric difference keeps values found on exactly one side.

## Union

~~~js
const frontend = new Set(["HTML", "CSS"]);
const backend = new Set(["JavaScript", "SQL"]);
const allSkills = new Set([...frontend, ...backend]);

console.log([...allSkills]); // ["HTML", "CSS", "JavaScript", "SQL"]
~~~

## Intersection

~~~js
const first = new Set(["a", "b", "c"]);
const second = new Set(["b", "c", "d"]);
const shared = new Set([...first].filter((value) => second.has(value)));

console.log([...shared]); // ["b", "c"]
~~~

## Difference and symmetric difference

~~~js
const onlyFirst = new Set([...first].filter((value) => !second.has(value)));
const onlySecond = new Set([...second].filter((value) => !first.has(value)));
const eitherButNotBoth = new Set([...onlyFirst, ...onlySecond]);

console.log([...onlyFirst]); // ["a"]
console.log([...eitherButNotBoth]); // ["a", "d"]
~~~

Some modern JavaScript runtimes provide built-in union, intersection, difference, and symmetricDifference methods. The examples above show the logic directly and work broadly.

## Subset check

~~~js
const required = new Set(["HTML", "CSS"]);
const available = new Set(["HTML", "CSS", "JavaScript"]);
const isSubset = [...required].every((item) => available.has(item));
console.log(isSubset); // true
~~~

## Exercises with solutions

### Exercise 1

Find the shared numbers.

~~~js
const a = new Set([1, 2, 3]);
const b = new Set([2, 3, 4]);
console.log([...a].filter((value) => b.has(value))); // [2, 3]
~~~

### Exercise 2

Combine two sets while keeping each color once.

~~~js
const warm = new Set(["red", "orange"]);
const all = new Set([...warm, "orange", "blue"]);
console.log([...all]); // ["red", "orange", "blue"]
~~~

## Coding challenge - Compare course enrollment

Find learners enrolled in both courses and learners enrolled only in the first:

~~~js
const design = new Set(["Ari", "Mina", "Dev"]);
const JavaScript = new Set(["Mina", "Dev", "Noor"]);
const both = [...design].filter((name) => JavaScript.has(name));
const designOnly = [...design].filter((name) => !JavaScript.has(name));

console.log(both); // ["Mina", "Dev"]
console.log(designOnly); // ["Ari"]
~~~

## Key takeaways

- Union combines values without duplicates.
- Intersection keeps shared values.
- Difference keeps values present on one side but not the other.
- Membership tests make set operations straightforward to express.

| Previous | Next |
| --- | --- |
| [Use JavaScript Set Methods](075-use-javascript-set-methods.md) | [Use WeakSets for Object Membership](077-use-weaksets-for-object-membership.md) |
## References

- [Set operations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set#implementing_basic_set_operations)
