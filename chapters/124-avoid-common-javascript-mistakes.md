# Chapter 124 - Avoid Common JavaScript Mistakes

| Previous | Next |
| --- | --- |
| [Write Maintainable JavaScript](123-write-maintainable-javascript.md) | [Improve JavaScript Performance Thoughtfully](125-improve-javascript-performance-thoughtfully.md) |

Many JavaScript bugs come from small differences between what code says and what the author meant. These examples show common traps and ways to make intent clear.

## Assignment versus comparison

~~~js
let isOpen = false;
if (isOpen = true) {
    console.log("This runs because the assignment evaluates to true.");
}
~~~

Use strict equality when comparison is intended:

~~~js
if (isOpen === true) {
    console.log("Open");
}
~~~

For a boolean variable, `if (isOpen)` is usually clearer.

## Strings and numbers behave differently

~~~js
console.log("8" + 2); // "82"
console.log("8" - 2); // 6
~~~

Convert form values before arithmetic:

~~~js
const quantity = Number("8");
console.log(quantity + 2); // 10
~~~

## Floating point values are approximate

~~~js
console.log(0.1 + 0.2 === 0.3); // false
~~~

For display or currency, use integer minor units where appropriate, or apply a clear rounding strategy. Do not rely on exact decimal equality for binary floating point calculations.

~~~js
const cents = 10 + 20;
console.log(cents === 30); // true
~~~

## Check array and object values carefully

~~~js
console.log(typeof []); // "object"
console.log(Array.isArray([])); // true
~~~

Arrays and objects are references. Assigning one variable to another does not create an independent copy.

~~~js
const original = [1, 2];
const sameArray = original;
sameArray.push(3);
console.log(original); // [1, 2, 3]
~~~

## Use braces and explicit returns

~~~js
const getDouble = (value) => {
    return value * 2;
};
~~~

When an arrow function uses braces, include `return` if a value should be returned. Without it, the function returns `undefined`.

## Avoid assuming every value exists

~~~js
const member = {};
console.log(member.contact.email); // TypeError
~~~

If a nested value is optional, use a guarded access:

~~~js
console.log(member.contact?.email ?? "No email");
~~~

If it is required, validate it and report the missing data instead of hiding the issue.

## Exercises with answers

1. **What is the result of `"6" + 4`?**

   The string `"64"`.

2. **How do you check whether a value is an array?**

   Use `Array.isArray(value)`.

3. **Why can `0.1 + 0.2 === 0.3` be false?**

   Many decimal fractions cannot be represented exactly in binary floating point.

### Coding challenge with solution

Correct a total calculation that receives form values as strings, and reject invalid quantities.

~~~js
function calculateLineTotal(rawPrice, rawQuantity) {
    const price = Number(rawPrice);
    const quantity = Number(rawQuantity);

    if (!Number.isFinite(price) || !Number.isInteger(quantity) || quantity < 0) {
        return { error: "Enter a valid price and whole quantity." };
    }

    return { total: price * quantity };
}

console.log(calculateLineTotal("4.5", "3")); // { total: 13.5 }
console.log(calculateLineTotal("4.5", "three")); // error result
~~~

| Previous | Next |
| --- | --- |
| [Write Maintainable JavaScript](123-write-maintainable-javascript.md) | [Improve JavaScript Performance Thoughtfully](125-improve-javascript-performance-thoughtfully.md) |
## References

- [JavaScript error reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors)
