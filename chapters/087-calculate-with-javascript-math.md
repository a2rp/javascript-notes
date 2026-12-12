# Chapter 087 - Calculate with JavaScript Math

| Previous | Next |
| --- | --- |
| [Generate Values on Demand](086-generate-values-on-demand.md) | [Choose JavaScript Math Methods](088-choose-javascript-math-methods.md) |

The built-in Math object provides constants and functions for common calculations. It is used directly, without creating a new Math instance.

## Round values

~~~js
console.log(Math.round(4.4)); // 4
console.log(Math.round(4.5)); // 5
console.log(Math.floor(4.9)); // 4
console.log(Math.ceil(4.1)); // 5
console.log(Math.trunc(-4.8)); // -4
~~~

floor moves toward negative infinity, ceil toward positive infinity, and trunc removes the decimal part toward zero.

## Find minimum and maximum

~~~js
console.log(Math.min(8, 2, 11)); // 2
console.log(Math.max(8, 2, 11)); // 11

const scores = [8, 2, 11];
console.log(Math.max(...scores)); // 11
~~~

## Powers, roots, and absolute values

~~~js
console.log(Math.pow(3, 2)); // 9
console.log(3 ** 2); // 9, exponent operator
console.log(Math.sqrt(81)); // 9
console.log(Math.abs(-12)); // 12
~~~

## Useful constants

~~~js
const circleArea = Math.PI * 4 ** 2;
console.log(circleArea);
console.log(Math.E);
~~~

## Floating point precision

Binary floating point cannot represent every decimal exactly:

~~~js
console.log(0.1 + 0.2); // 0.30000000000000004
console.log(Number((0.1 + 0.2).toFixed(2))); // 0.3
~~~

Use integer minor units such as cents for many currency calculations, or use an appropriate decimal library for precision-sensitive work.

## Exercises with solutions

### Exercise 1

Round 7.6 down and up.

~~~js
console.log(Math.floor(7.6)); // 7
console.log(Math.ceil(7.6)); // 8
~~~

### Exercise 2

Find the absolute difference between 18 and 25.

~~~js
console.log(Math.abs(18 - 25)); // 7
~~~

## Coding challenge - Fit a value in a range

Clamp a number so it cannot go below 0 or above 100:

~~~js
const value = 127;
const clamped = Math.min(100, Math.max(0, value));
console.log(clamped); // 100
~~~

## Key takeaways

- Math offers rounding, extrema, powers, roots, and other operations.
- floor, ceil, round, and trunc have different rules.
- Expand an array with spread to pass its values to min or max.
- Floating-point decimal results may need explicit rounding.

| Previous | Next |
| --- | --- |
| [Generate Values on Demand](086-generate-values-on-demand.md) | [Choose JavaScript Math Methods](088-choose-javascript-math-methods.md) |
## References

- [Math](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math)
