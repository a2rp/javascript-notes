# Chapter 066 - Store Ordered Data in JavaScript Arrays

| Previous | Next |
| --- | --- |
| [Review JavaScript Date Methods](065-review-javascript-date-methods.md) | [Create Arrays Safely](067-create-arrays-safely.md) |

An array stores an ordered list of values. Each item has a numeric index, starting at 0. Arrays are useful when values belong together and their order matters.

## Create an array

~~~js
const colors = ["black", "white", "gray"];
const scores = [8, 12, 15];
const mixed = ["Ari", 4, true];

console.log(colors[0]); // black
console.log(colors[2]); // gray
~~~

Arrays can contain values of different types, but keeping a consistent item shape often makes code easier to use.

## Read and change items

~~~js
const tools = ["editor", "browser", "terminal"];

tools[1] = "devtools";
console.log(tools[1]); // devtools
console.log(tools.length); // 3
~~~

The last item is at index length - 1:

~~~js
console.log(tools[tools.length - 1]); // terminal
~~~

## Add and remove at the end

~~~js
const queue = ["first"];

queue.push("second"); // add at the end
const removed = queue.pop(); // remove from the end

console.log(queue); // ["first"]
console.log(removed); // second
~~~

## Arrays can contain objects and other arrays

~~~js
const learners = [
    { name: "Ari", score: 9 },
    { name: "Mina", score: 10 },
];

console.log(learners[1].name); // Mina
~~~

~~~js
const grid = [
    ["A", "B"],
    ["C", "D"],
];

console.log(grid[1][0]); // C
~~~

## Iterate over items

~~~js
const steps = ["plan", "build", "review"];

for (const step of steps) {
    console.log(step);
}
~~~

## Common mistakes

- Array indexes start at 0, not 1.
- length counts items, so the last valid index is length - 1.
- Reading an out-of-range index returns undefined.
- Do not use an array when the values are better represented by named object properties.

## Exercises with solutions

### Exercise 1

Read the first and last fruits.

~~~js
const fruits = ["pear", "plum", "mango"];
console.log(fruits[0]); // pear
console.log(fruits[fruits.length - 1]); // mango
~~~

### Exercise 2

Change the second value to 20 and print the new length.

~~~js
const values = [5, 10, 15];
values[1] = 20;
console.log(values); // [5, 20, 15]
console.log(values.length); // 3
~~~

## Coding challenge - Track daily practice

Store three completed topics, add a fourth, then print each topic with a loop:

~~~js
const topics = ["variables", "conditions", "functions"];
topics.push("objects");

for (const topic of topics) {
    console.log("Practiced: " + topic);
}
~~~

## Key takeaways

- Arrays keep ordered values under numeric indexes.
- Indexes start at zero and length gives the item count.
- Arrays can store primitives, objects, and nested arrays.
- Use loops to process array items.

| Previous | Next |
| --- | --- |
| [Review JavaScript Date Methods](065-review-javascript-date-methods.md) | [Create Arrays Safely](067-create-arrays-safely.md) |
## References

- [Indexed collections](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Indexed_collections)
