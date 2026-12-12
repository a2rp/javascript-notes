# Chapter 084 - Loop Through JavaScript Iterables

| Previous | Next |
| --- | --- |
| [Control Repeated Work with JavaScript Loops](083-control-repeated-work-with-javascript-loops.md) | [Read Values from JavaScript Iterators](085-read-values-from-javascript-iterators.md) |

An iterable is a value that can provide its items one at a time. Arrays, strings, Maps, and Sets are common built-in iterables.

## for...of reads values

~~~js
const colors = ["red", "green", "blue"];
for (const color of colors) {
    console.log(color);
}
~~~

Strings are iterable by Unicode code point:

~~~js
for (const character of "Hi!") {
    console.log(character); // H, i, !
}
~~~

Maps iterate as key-value pairs, and Sets iterate over their values:

~~~js
const scores = new Map([["Ari", 8], ["Mina", 10]]);
for (const [name, score] of scores) {
    console.log(name + ": " + score);
}
~~~

## Use spread with iterables

~~~js
const letters = [..."cat"];
console.log(letters); // ["c", "a", "t"]

const combined = [...new Set([1, 1, 2])];
console.log(combined); // [1, 2]
~~~

## Iterable versus array-like

An array-like value has indexed properties and a length, but may not be iterable. Array.from can convert many array-like values and iterables into arrays:

~~~js
function showArguments() {
    const list = Array.from(arguments);
    console.log(list);
}
showArguments("a", "b"); // ["a", "b"]
~~~

## Custom iterable preview

An object becomes iterable by implementing a method at Symbol.iterator that returns an iterator. The next chapter explains the iterator protocol in detail:

~~~js
const word = "go";
console.log([...word]); // ["g", "o"]
~~~

## Exercises with solutions

### Exercise 1

Print each character in the word "code".

~~~js
for (const letter of "code") {
    console.log(letter);
}
~~~

### Exercise 2

Convert a Set to an array.

~~~js
const unique = new Set(["a", "b"]);
const array = [...unique];
console.log(array); // ["a", "b"]
~~~

## Coding challenge - Read a Map of supplies

Loop through each name and quantity:

~~~js
const supplies = new Map([
    ["paper", 4],
    ["markers", 2],
]);

for (const [name, quantity] of supplies) {
    console.log(name + " - " + quantity);
}
~~~

## Key takeaways

- Iterable values can provide a sequence of values.
- for...of consumes iterable values directly.
- Arrays, strings, Maps, and Sets are built-in iterables.
- Spread and Array.from can turn iterable values into arrays.

| Previous | Next |
| --- | --- |
| [Control Repeated Work with JavaScript Loops](083-control-repeated-work-with-javascript-loops.md) | [Read Values from JavaScript Iterators](085-read-values-from-javascript-iterators.md) |
## References

- [Iteration protocols](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols)
