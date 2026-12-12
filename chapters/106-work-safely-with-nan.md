# Chapter 106 - Work Safely with NaN

| Previous | Next |
| --- | --- |
| [Understand Undefined Values](105-understand-undefined-values.md) | [Convert Values with toString](107-convert-values-with-tostring.md) |

`NaN` means “Not a Number.” It is a numeric value used when a numeric operation cannot produce a meaningful number.

## How NaN appears

~~~js
console.log(Number("hello")); // NaN
console.log(0 / 0); // NaN
console.log(Math.sqrt(-1)); // NaN
~~~

Invalid arithmetic can keep producing NaN:

~~~js
console.log(NaN + 4); // NaN
console.log(NaN * 10); // NaN
~~~

## Check with Number.isNaN

NaN is unusual because it is not equal to itself. Avoid checking it with equality.

~~~js
console.log(NaN === NaN); // false
console.log(Number.isNaN(NaN)); // true
console.log(Number.isNaN("hello")); // false
~~~

`Number.isNaN()` only returns true for the actual NaN value and does not coerce its argument. The older global `isNaN()` converts values first, which can produce surprising results.

~~~js
console.log(isNaN("hello")); // true after conversion
console.log(Number.isNaN("hello")); // false
~~~

## Validate numeric input

~~~js
function readScore(input) {
    const score = Number(input);
    if (Number.isNaN(score)) return "Enter a valid number";
    return score;
}

console.log(readScore("42")); // 42
console.log(readScore("forty")); // message
~~~

An empty string converts to zero with `Number("")`, so validate required fields separately if empty input should be rejected.

## Exercises

1. Why does `NaN === NaN` return false?
2. Which check avoids converting a string before testing it for NaN?
3. What does `Number("")` return?

### Coding challenge

Create a safe division function that rejects invalid numbers and division by zero.

~~~js
function divide(leftInput, rightInput) {
    const left = Number(leftInput);
    const right = Number(rightInput);

    if (Number.isNaN(left) || Number.isNaN(right)) return "Invalid number";
    if (right === 0) return "Cannot divide by zero";
    return left / right;
}

console.log(divide("12", "3")); // 4
console.log(divide("12", "zero")); // Invalid number
~~~

| Previous | Next |
| --- | --- |
| [Understand Undefined Values](105-understand-undefined-values.md) | [Convert Values with toString](107-convert-values-with-tostring.md) |
## References

- [NaN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NaN)
