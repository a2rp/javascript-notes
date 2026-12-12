| [Previous: Use the JavaScript String Reference](033-use-the-javascript-string-reference.md) | [Next: Convert and Format Values with JavaScript Number Methods](035-convert-and-format-values-with-javascript-number-methods.md) |
| --- | ---: |

# 034 - Work with JavaScript Numbers

**Course section:** JavaScript numbers  
**Prerequisites:** Chapters 001 to 033. You should know variables, arithmetic, comparisons, and strings.  
**Core idea:** JavaScript uses the Number type for ordinary whole numbers and decimal values, with a few important precision and conversion rules.

## One type for ordinary numbers

JavaScript uses the Number type for integers and floating-point values:

~~~js
const students = 24;
const temperature = 21.5;

console.log(typeof students);
console.log(typeof temperature);
~~~

Both results are "number". There is no separate everyday integer type.

## Write number literals

Use digits with an optional decimal point:

~~~js
const whole = 120;
const decimal = 0.75;
const anotherDecimal = 12.0;

console.log(whole, decimal, anotherDecimal);
~~~

Trailing zeroes after the decimal point do not change the numeric value.

## Use exponent notation

Exponent notation is useful for very large or very small values:

~~~js
const million = 1e6;
const tinyFraction = 5e-4;

console.log(million);
console.log(tinyFraction);
~~~

1e6 means 1 multiplied by 10 to the power of 6. 5e-4 means 5 multiplied by 10 to the power of -4.

## Use other number bases

JavaScript supports hexadecimal, binary, and octal number literals:

~~~js
const hexColorPart = 0xff;
const permissionBits = 0b1010;
const octalValue = 0o17;

console.log(hexColorPart);
console.log(permissionBits);
console.log(octalValue);
~~~

These values are still Number values. Prefixes identify the literal's base: 0x for hexadecimal, 0b for binary, and 0o for octal.

You can also convert a number to a chosen base for display:

~~~js
const value = 31;

console.log(value.toString(2));
console.log(value.toString(16));
~~~

The results are "11111" and "1f". These are strings that display the number in another base.

## Understand floating-point precision

Many decimal fractions cannot be represented exactly in binary floating-point:

~~~js
console.log(0.1 + 0.2);
console.log(0.1 + 0.2 === 0.3);
~~~

The sum may display as 0.30000000000000004, and the strict comparison is false. This is expected for binary floating-point arithmetic.

For a display that needs a fixed number of decimal places, round for presentation:

~~~js
const total = 0.1 + 0.2;
console.log(total.toFixed(2));
~~~

toFixed returns a string. For precise money calculations, a common approach is to store whole minor units such as cents and format them for display.

~~~js
const priceInCents = 1299;
const price = (priceInCents / 100).toFixed(2);

console.log(price);
~~~

## Recognize NaN

NaN means "Not a Number". It appears when a numeric operation cannot produce a valid number:

~~~js
const result = 10 / "apples";

console.log(result);
console.log(Number.isNaN(result));
~~~

NaN has a surprising property: it is not equal to itself.

~~~js
console.log(NaN === NaN);
console.log(Number.isNaN(NaN));
~~~

Use Number.isNaN to test for NaN. Avoid comparing a value directly to NaN.

## Recognize Infinity

Positive and negative Infinity represent values beyond the finite Number range:

~~~js
console.log(1 / 0);
console.log(-1 / 0);
console.log(Number.isFinite(1 / 0));
~~~

Number.isFinite returns false for Infinity, negative Infinity, and NaN. It returns true for ordinary finite numbers:

~~~js
console.log(Number.isFinite(42));
console.log(Number.isFinite(Infinity));
~~~

## Know the safe integer range

JavaScript Number can represent many whole numbers exactly, but not every very large integer. The safe integer range is bounded by Number.MAX_SAFE_INTEGER and Number.MIN_SAFE_INTEGER.

~~~js
console.log(Number.MAX_SAFE_INTEGER);
console.log(Number.MIN_SAFE_INTEGER);
console.log(Number.isSafeInteger(9007199254740991));
console.log(Number.isSafeInteger(9007199254740992));
~~~

If an application must represent integers outside this safe range exactly, use BigInt. The next chapters introduce that type.

## Avoid implicit conversion surprises

The plus operator can add numbers or join strings:

~~~js
console.log(5 + 3);
console.log("5" + 3);
~~~

The first result is 8. The second is the string "53". Convert data intentionally when it may come from a text field:

~~~js
const quantityText = "4";
const quantity = Number(quantityText);
const doubled = quantity * 2;

console.log(doubled);
~~~

Conversion details are covered in the number methods chapter. Always validate user input before treating it as a useful number.

## Common mistakes

- Expecting integers and decimals to have different typeof results.
- Expecting every decimal fraction to add exactly in binary floating-point.
- Thinking toFixed returns a number. It returns a string.
- Checking NaN with equality instead of Number.isNaN.
- Treating Infinity as an ordinary finite value.
- Assuming every very large integer is represented exactly as a Number.
- Forgetting that plus joins when one operand is a string.

## Exercises with solutions

### Exercise 1 - Identify numeric values

Print the type of a whole number and a decimal number.

~~~js
const count = 6;
const rating = 4.8;

console.log(typeof count);
console.log(typeof rating);
~~~

### Exercise 2 - Read exponent notation

Calculate the values represented by 3e3 and 8e-2.

~~~js
console.log(3e3);
console.log(8e-2);
~~~

### Exercise 3 - Check an invalid calculation

Create an invalid numeric result and check it safely.

~~~js
const invalidResult = Number("not a number");
console.log(Number.isNaN(invalidResult));
~~~

### Exercise 4 - Check an integer boundary

Check whether a large value is a safe integer.

~~~js
const largeValue = 9007199254740992;
console.log(Number.isSafeInteger(largeValue));
~~~

## Coding challenges with solutions

### Challenge 1 - Display a measured value

Add two decimal readings and display the result to two decimal places.

~~~js
const firstReading = 12.35;
const secondReading = 0.4;
const displayReading = (firstReading + secondReading).toFixed(2);

console.log(displayReading);
~~~

### Challenge 2 - Convert a base-16 code

Convert the hexadecimal string "2a" to a decimal Number.

~~~js
const hexText = "2a";
const decimalValue = Number.parseInt(hexText, 16);

console.log(decimalValue);
~~~

### Challenge 3 - Validate a finite measurement

Check whether a value is a finite number before using it.

~~~js
const measurement = Number("18.6");

if (Number.isFinite(measurement)) {
    console.log("Measurement accepted:", measurement);
} else {
    console.log("Enter a finite number");
}
~~~

## Review

- Ordinary integers and decimals share the Number type.
- Exponent and base-prefixed literals are alternate ways to write numbers.
- Floating-point calculations can have small representation differences.
- Number.isNaN, Number.isFinite, and Number.isSafeInteger answer different checks.
- Use BigInt when exact integer values are needed outside the safe integer range.

| [Previous: Use the JavaScript String Reference](033-use-the-javascript-string-reference.md) | [Next: Convert and Format Values with JavaScript Number Methods](035-convert-and-format-values-with-javascript-number-methods.md) |
| --- | ---: |
## References

- [Numbers and strings](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Numbers_and_strings)
