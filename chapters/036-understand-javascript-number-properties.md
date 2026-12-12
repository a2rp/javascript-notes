| [Previous: Convert and Format Values with JavaScript Number Methods](035-convert-and-format-values-with-javascript-number-methods.md) | [Next: Use the JavaScript Number Reference](037-use-the-javascript-number-reference.md) |
| --- | ---: |

# 036 - Understand JavaScript Number Properties

**Course section:** JavaScript numbers  
**Prerequisites:** Chapters 001 to 035. You should know Number values, floating-point behavior, and validation methods.  
**Core idea:** The Number object exposes named limits and special values that describe what ordinary JavaScript numbers can represent.

## Number properties belong to Number

These properties are read from Number, not from a number variable:

~~~js
console.log(Number.MAX_VALUE);
console.log(Number.MIN_VALUE);

const amount = 8;
console.log(amount.MAX_VALUE);
~~~

The final expression is undefined. Use Number.MAX_VALUE to read the property.

## Maximum and minimum finite values

Number.MAX_VALUE is the largest finite positive Number value. A calculation beyond the available range can become Infinity.

~~~js
console.log(Number.MAX_VALUE);
console.log(Number.MAX_VALUE * 2);
~~~

Number.MIN_VALUE is the smallest positive Number value greater than zero. It is not the most negative number.

~~~js
console.log(Number.MIN_VALUE);
console.log(-Number.MAX_VALUE);
~~~

MIN_VALUE is extremely close to zero. The most negative finite value is the negative of MAX_VALUE.

## Safe integer boundaries

Number.MAX_SAFE_INTEGER and Number.MIN_SAFE_INTEGER mark the largest and smallest integer values that can be represented and compared exactly as Number values.

~~~js
console.log(Number.MAX_SAFE_INTEGER);
console.log(Number.MIN_SAFE_INTEGER);
~~~

The safe range is from -(2 to the power of 53 minus 1) through 2 to the power of 53 minus 1.

~~~js
const largestSafe = Number.MAX_SAFE_INTEGER;
const nextInteger = largestSafe + 1;

console.log(Number.isSafeInteger(largestSafe));
console.log(Number.isSafeInteger(nextInteger));
~~~

Beyond this range, different mathematical integers can map to the same Number value. Use BigInt when exact larger integers are needed.

## Floating-point tolerance with EPSILON

Number.EPSILON is the gap between 1 and the next representable Number greater than 1:

~~~js
console.log(Number.EPSILON);
console.log(1 + Number.EPSILON > 1);
~~~

For numbers near 1, EPSILON can help compare results that may differ by tiny floating-point rounding:

~~~js
const calculated = 0.1 + 0.2;
const expected = 0.3;
const closeEnough = Math.abs(calculated - expected) < Number.EPSILON;

console.log(closeEnough);
~~~

This fixed tolerance is suitable only for values around this scale. For values with very different sizes, choose an appropriate tolerance for the problem.

## Special Number values

Number.POSITIVE_INFINITY and Number.NEGATIVE_INFINITY name the two infinite values:

~~~js
console.log(Number.POSITIVE_INFINITY);
console.log(Number.NEGATIVE_INFINITY);
console.log(1 / 0);
console.log(-1 / 0);
~~~

Number.NaN names the special not-a-number value:

~~~js
const unknownResult = Number.NaN;

console.log(unknownResult);
console.log(Number.isNaN(unknownResult));
~~~

Use Number.isFinite to distinguish ordinary finite values from Infinity and NaN. Use Number.isNaN to test for NaN.

## Property quick guide

| Property | Meaning |
| --- | --- |
| Number.EPSILON | Gap between 1 and the next larger representable Number |
| Number.MAX_VALUE | Largest finite positive Number |
| Number.MIN_VALUE | Smallest positive Number above zero |
| Number.MAX_SAFE_INTEGER | Largest exactly safe integer |
| Number.MIN_SAFE_INTEGER | Smallest exactly safe integer |
| Number.POSITIVE_INFINITY | Positive infinite value |
| Number.NEGATIVE_INFINITY | Negative infinite value |
| Number.NaN | Special not-a-number value |

## Common mistakes

- Reading properties from a number variable instead of Number.
- Treating Number.MIN_VALUE as the most negative number.
- Confusing the finite number range with the safe integer range.
- Assuming every integer beyond MAX_SAFE_INTEGER is exact.
- Using Number.EPSILON as a universal comparison tolerance for all scales.
- Comparing a value to NaN with equality instead of Number.isNaN.

## Exercises with solutions

### Exercise 1 - Read the safe boundaries

Print the maximum and minimum safe integer.

~~~js
console.log(Number.MAX_SAFE_INTEGER);
console.log(Number.MIN_SAFE_INTEGER);
~~~

### Exercise 2 - Identify the smallest positive value

Print the smallest positive Number value.

~~~js
console.log(Number.MIN_VALUE);
~~~

### Exercise 3 - Detect overflow

Multiply the largest finite number by 2 and check whether the result is finite.

~~~js
const overflowResult = Number.MAX_VALUE * 2;
console.log(Number.isFinite(overflowResult));
~~~

### Exercise 4 - Compare a close calculation

Check whether 0.1 plus 0.2 is within Number.EPSILON of 0.3.

~~~js
const actual = 0.1 + 0.2;
const isClose = Math.abs(actual - 0.3) < Number.EPSILON;

console.log(isClose);
~~~

## Coding challenges with solutions

### Challenge 1 - Guard an integer identifier

Accept a value only if it is a safe integer.

~~~js
const recordId = 9007199254740992;

if (Number.isSafeInteger(recordId)) {
    console.log("Identifier accepted");
} else {
    console.log("Identifier is outside the safe integer range");
}
~~~

### Challenge 2 - Check a calculation result

Divide two values and report whether the result is finite.

~~~js
const totalDistance = 120;
const elapsedHours = 0;
const speed = totalDistance / elapsedHours;

if (Number.isFinite(speed)) {
    console.log("Speed:", speed);
} else {
    console.log("The calculation did not produce a finite value");
}
~~~

### Challenge 3 - Compare rounded measurements

Write a helper that checks two values using a caller-provided tolerance.

~~~js
const nearlyEqual = (first, second, tolerance) =>
    Math.abs(first - second) <= tolerance;

console.log(nearlyEqual(10.001, 10, 0.01));
console.log(nearlyEqual(10.1, 10, 0.01));
~~~

Choosing the tolerance is part of the problem. Number.EPSILON alone is not the right tolerance for every scale.

## Review

- Number properties are accessed through Number.
- MIN_VALUE is a tiny positive value, while -MAX_VALUE is the most negative finite value.
- Safe integer limits identify exact whole-number values.
- EPSILON can help with close comparisons when paired with a suitable tolerance.
- Infinity and NaN are special Number values that should be checked explicitly.

| [Previous: Convert and Format Values with JavaScript Number Methods](035-convert-and-format-values-with-javascript-number-methods.md) | [Next: Use the JavaScript Number Reference](037-use-the-javascript-number-reference.md) |
| --- | ---: |
## References

- [Number properties](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number#static_properties)
