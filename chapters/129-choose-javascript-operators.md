# Chapter 129 - Choose JavaScript Operators

| Previous | Next |
| --- | --- |
| [Avoid Reserved Words as Identifiers](128-avoid-reserved-words-as-identifiers.md) | [Understand JavaScript Operator Precedence](130-understand-javascript-operator-precedence.md) |

Operators combine values, compare them, assign them, or make decisions. Choose operators that match the meaning of the data and use parentheses when they make intent easier to see.

## Arithmetic operators

~~~js
console.log(9 + 4); // 13
console.log(9 - 4); // 5
console.log(9 * 4); // 36
console.log(9 / 4); // 2.25
console.log(9 % 4); // 1, remainder
console.log(2 ** 3); // 8
~~~

## Comparison and logical operators

~~~js
console.log(7 === 7); // true
console.log(7 !== "7"); // true
console.log(7 > 5); // true
console.log(true && false); // false
console.log(true || false); // true
console.log(!true); // false
~~~

Prefer strict equality to avoid automatic type conversion during comparison.

## Assignment operators

~~~js
let score = 10;
score += 5; // score = score + 5
score *= 2; // score = score * 2
score++;    // add one
~~~

## Conditional and nullish operators

~~~js
const status = isReady ? "Ready" : "Waiting";
const displayName = user.name ?? "Guest";
const email = user.contact?.email;
~~~

The conditional operator chooses between two expressions. `??` uses the fallback only for null or undefined. `?.` stops property access when the value on its left is nullish.

## Type and bitwise operators

~~~js
console.log(typeof 12); // "number"
console.log("title" in { title: "Note" }); // true
console.log([] instanceof Array); // true
console.log(5 & 3); // 1, bitwise AND
~~~

Bitwise operators work on integer representations and are less common in everyday interface code. Use them when the problem specifically requires bit-level operations.

## Exercises with answers

1. **Which equality operator compares without converting operand types?**

   `===`.

2. **Which operator preserves a fallback when the left value is zero?**

   `??`, because zero is not null or undefined.

3. **What does `9 % 4` return?**

   `1`, the remainder after division.

### Coding challenge with solution

Use operators to calculate a subtotal, apply a discount only for valid values, and return a readable result.

~~~js
function priceAfterDiscount(unitPrice, quantity, discountRate) {
    const subtotal = unitPrice * quantity;
    const safeRate = discountRate >= 0 && discountRate <= 1 ? discountRate : 0;
    return subtotal * (1 - safeRate);
}

console.log(priceAfterDiscount(10, 3, 0.2)); // 24
~~~

| Previous | Next |
| --- | --- |
| [Avoid Reserved Words as Identifiers](128-avoid-reserved-words-as-identifiers.md) | [Understand JavaScript Operator Precedence](130-understand-javascript-operator-precedence.md) |
## References

- [Expressions and operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators)
