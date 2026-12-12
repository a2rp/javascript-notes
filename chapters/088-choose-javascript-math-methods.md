# Chapter 088 - Choose JavaScript Math Methods

| Previous | Next |
| --- | --- |
| [Calculate with JavaScript Math](087-calculate-with-javascript-math.md) | [Create Random Values with JavaScript](089-create-random-values-with-javascript.md) |

Math includes functions for rounding, powers, roots, trigonometry, logarithms, and more. Choose a method based on the operation, and check how it handles negative values and special inputs.

## Rounding and sign

~~~js
console.log(Math.round(2.6)); // 3
console.log(Math.floor(-2.1)); // -3
console.log(Math.ceil(-2.1)); // -2
console.log(Math.trunc(-2.9)); // -2
console.log(Math.sign(-8)); // -1
~~~

## Powers and roots

~~~js
console.log(Math.sqrt(49)); // 7
console.log(Math.cbrt(27)); // 3
console.log(Math.hypot(3, 4)); // 5
console.log(2 ** 5); // 32
~~~

## Trigonometry uses radians

~~~js
const radians = (degrees) => (degrees * Math.PI) / 180;
console.log(Math.sin(radians(30))); // approximately 0.5
~~~

Convert degrees before calling sin, cos, or tan.

## Logarithms and special numbers

~~~js
console.log(Math.log(Math.E)); // 1
console.log(Math.log10(1000)); // 3
console.log(Number.isNaN(Math.sqrt(-1))); // true
~~~

## Choose the right helper

~~~js
const values = [12, 5, 18];
const lowest = Math.min(...values);
const highest = Math.max(...values);
const distance = Math.abs(-6);

console.log(lowest, highest, distance); // 5, 18, 6
~~~

## Exercises with solutions

### Exercise 1

Calculate the hypotenuse for sides 5 and 12.

~~~js
console.log(Math.hypot(5, 12)); // 13
~~~

### Exercise 2

Convert 180 degrees to radians.

~~~js
const valueInRadians = (180 * Math.PI) / 180;
console.log(valueInRadians); // Math.PI
~~~

## Coding challenge - Normalize a progress value

Keep the value between 0 and 1, then round it to two decimal places:

~~~js
const rawProgress = 1.278;
const bounded = Math.min(1, Math.max(0, rawProgress));
const progress = Number(bounded.toFixed(2));
console.log(progress); // 1
~~~

## Key takeaways

- Pick the Math function that matches the intended operation.
- Rounding functions treat negative values differently.
- Trigonometric functions expect radians.
- Inspect special results such as NaN and Infinity when inputs may be unusual.

| Previous | Next |
| --- | --- |
| [Calculate with JavaScript Math](087-calculate-with-javascript-math.md) | [Create Random Values with JavaScript](089-create-random-values-with-javascript.md) |
## References

- [Math methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math#static_methods)
