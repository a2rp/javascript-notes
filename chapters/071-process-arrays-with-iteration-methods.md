# Chapter 071 - Process Arrays with Iteration Methods

| Previous | Next |
| --- | --- |
| [Sort JavaScript Arrays Predictably](070-sort-javascript-arrays-predictably.md) | [Review JavaScript Array Methods](072-review-javascript-array-methods.md) |

Array iteration methods run a callback for array items. Choose a method based on the result you need: an action, a transformed array, selected items, or one combined value.

## forEach for an action

~~~js
const tasks = ["read", "practice", "review"];
tasks.forEach((task, index) => {
    console.log(index + ": " + task);
});
~~~

forEach does not create a useful transformed result. Use a loop or forEach for side effects such as logging.

## map to transform every item

~~~js
const prices = [10, 20, 30];
const withTax = prices.map((price) => price * 1.1);
console.log(withTax); // [11, 22, 33]
~~~

map returns a new array with the callback result for each item.

## filter to keep matching items

~~~js
const scores = [4, 9, 6, 10];
const passing = scores.filter((score) => score >= 7);
console.log(passing); // [9, 10]
~~~

## reduce to combine items

~~~js
const numbers = [2, 3, 4];
const product = numbers.reduce((total, number) => total * number, 1);
console.log(product); // 24
~~~

The initial value makes the starting accumulator explicit and handles empty arrays predictably.

## Flat map

~~~js
const sentences = ["learn JS", "build apps"];
const words = sentences.flatMap((sentence) => sentence.split(" "));
console.log(words); // ["learn", "JS", "build", "apps"]
~~~

## Avoid mutating the source inside callbacks

~~~js
const counts = [1, 2, 3];
const doubled = counts.map((count) => count * 2);
console.log(counts); // [1, 2, 3]
console.log(doubled); // [2, 4, 6]
~~~

Prefer returning the callback result rather than changing unrelated state.

## Exercises with solutions

### Exercise 1

Create a new array where each number is tripled.

~~~js
const values = [1, 2, 3];
console.log(values.map((value) => value * 3)); // [3, 6, 9]
~~~

### Exercise 2

Keep only short labels with at most four characters.

~~~js
const labels = ["sun", "cloud", "rain"];
console.log(labels.filter((label) => label.length <= 4)); // ["sun", "rain"]
~~~

### Exercise 3

Find the total of the supplied numbers.

~~~js
const costs = [5, 7, 8];
const total = costs.reduce((sum, cost) => sum + cost, 0);
console.log(total); // 20
~~~

## Coding challenge - Summarize a study plan

Return completed tasks as a new list and count the total study minutes:

~~~js
const sessions = [
    { topic: "arrays", minutes: 20, done: true },
    { topic: "sets", minutes: 15, done: false },
    { topic: "maps", minutes: 25, done: true },
];

const completedTopics = sessions
    .filter((session) => session.done)
    .map((session) => session.topic);
const totalMinutes = sessions.reduce(
    (sum, session) => sum + session.minutes,
    0,
);

console.log(completedTopics); // ["arrays", "maps"]
console.log(totalMinutes); // 60
~~~

## Key takeaways

- forEach runs an action for each item.
- map transforms every item into a new array.
- filter selects matching items.
- reduce combines items into one result.
- Start with the method that matches the result you want.

| Previous | Next |
| --- | --- |
| [Sort JavaScript Arrays Predictably](070-sort-javascript-arrays-predictably.md) | [Review JavaScript Array Methods](072-review-javascript-array-methods.md) |
## References

- [Array iteration methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#iteration_methods)
