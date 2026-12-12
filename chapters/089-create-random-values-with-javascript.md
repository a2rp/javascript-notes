# Chapter 089 - Create Random Values with JavaScript

| Previous | Next |
| --- | --- |
| [Choose JavaScript Math Methods](088-choose-javascript-math-methods.md) | [Describe Patterns with Regular Expressions](090-describe-patterns-with-regular-expressions.md) |

Math.random returns a pseudo-random number greater than or equal to 0 and less than 1. It is useful for simple selections and simulations, but it is not suitable for security-sensitive values.

## Random decimal

~~~js
const sample = Math.random();
console.log(sample); // from 0 up to, but not including, 1
~~~

## Random integer in a range

For an inclusive minimum and maximum, multiply by the size of the range and floor:

~~~js
function randomInteger(min, max) {
    return Math.floor(Math.random() * (max - min + 1)) + min;
}

console.log(randomInteger(1, 6)); // integer from 1 through 6
~~~

For a range that excludes its upper bound:

~~~js
function randomBelow(limit) {
    return Math.floor(Math.random() * limit);
}

console.log(randomBelow(10)); // 0 through 9
~~~

## Select a random array item

~~~js
const choices = ["red", "green", "blue"];
const choice = choices[Math.floor(Math.random() * choices.length)];
console.log(choice);
~~~

Guard against an empty list before selecting:

~~~js
function pick(items) {
    if (items.length === 0) return undefined;
    return items[Math.floor(Math.random() * items.length)];
}
~~~

## Security-sensitive randomness

Do not use Math.random for passwords, tokens, or cryptographic keys. Use the Web Crypto API's crypto.getRandomValues for security-sensitive random bytes, and use established APIs for token generation.

## Exercises with solutions

### Exercise 1

Write an inclusive random integer function for 5 through 9.

~~~js
const randomFiveToNine = () => Math.floor(Math.random() * 5) + 5;
console.log(randomFiveToNine());
~~~

### Exercise 2

Pick an item safely from a non-empty array.

~~~js
const colors = ["black", "white"];
const index = Math.floor(Math.random() * colors.length);
console.log(colors[index]);
~~~

## Coding challenge - Simulate a coin

Return either heads or tails with equal selection ranges:

~~~js
const coin = Math.random() < 0.5 ? "heads" : "tails";
console.log(coin);
~~~

## Key takeaways

- Math.random returns a value in the range 0 inclusive to 1 exclusive.
- Use the range width to create random integers.
- Check that a collection is not empty before selecting an item.
- Use cryptographic randomness for security-sensitive work.

| Previous | Next |
| --- | --- |
| [Choose JavaScript Math Methods](088-choose-javascript-math-methods.md) | [Describe Patterns with Regular Expressions](090-describe-patterns-with-regular-expressions.md) |
## References

- [Math.random()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random)
