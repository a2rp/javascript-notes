| [Previous: Work with JavaScript Numbers](034-work-with-javascript-numbers.md) | [Next: Understand JavaScript Number Properties](036-understand-javascript-number-properties.md) |
| --- | ---: |

# 035 - Convert and Format Values with JavaScript Number Methods

**Course section:** JavaScript numbers  
**Prerequisites:** Chapters 001 to 034. You should know numeric values, strings, and basic validation.  
**Core idea:** Number conversion methods turn text into numeric values, while number formatting methods create strings for display.

## Convert an entire value with Number

Number attempts to convert the whole input into a number:

~~~js
console.log(Number("42"));
console.log(Number(" 3.5 "));
console.log(Number(true));
console.log(Number(false));
console.log(Number(""));
~~~

Whitespace around a numeric string is ignored. true becomes 1, false becomes 0, and an empty string becomes 0.

Text that is not a complete numeric value becomes NaN:

~~~js
console.log(Number("42px"));
console.log(Number("one"));
~~~

Number("42px") returns NaN because the complete string is not numeric.

## Parse an integer with Number.parseInt

Number.parseInt reads an integer from the start of a string and stops when the text is no longer part of that number:

~~~js
console.log(Number.parseInt("42"));
console.log(Number.parseInt("42.9"));
console.log(Number.parseInt("42 items"));
console.log(Number.parseInt("items 42"));
~~~

The results are 42, 42, 42, and NaN. Leading spaces and a sign are allowed:

~~~js
console.log(Number.parseInt("  -18 boxes"));
~~~

Provide a radix when parsing a number written in another base:

~~~js
console.log(Number.parseInt("1011", 2));
console.log(Number.parseInt("2a", 16));
~~~

The results are 11 and 42.

## Parse a decimal with Number.parseFloat

Number.parseFloat reads a decimal number from the beginning of a string:

~~~js
console.log(Number.parseFloat("18.75"));
console.log(Number.parseFloat("18.75kg"));
console.log(Number.parseFloat("kg18.75"));
~~~

The results are 18.75, 18.75, and NaN. It also accepts an exponent:

~~~js
console.log(Number.parseFloat("2.5e2"));
~~~

## Choose Number or parse methods

Number validates the full string as numeric input. parseInt and parseFloat read a numeric prefix.

~~~js
console.log(Number("25px"));
console.log(Number.parseInt("25px", 10));
console.log(Number.parseFloat("25.5px"));
~~~

The first result is NaN, while the next results are 25 and 25.5. For user input that should be only a number, use Number and validate its result. Use parse methods when a numeric prefix is intentionally part of the input format.

## Format a number as text

toString converts a number to a string. Its optional radix selects a base from 2 through 36:

~~~js
const points = 42;

console.log(points.toString());
console.log(points.toString(2));
console.log(points.toString(16));
~~~

The displayed values are "42", "101010", and "2a".

## Set decimal places with toFixed

toFixed returns a string with the requested number of digits after the decimal point:

~~~js
const score = 8.456;

console.log(score.toFixed(0));
console.log(score.toFixed(2));
console.log(score.toFixed(4));
~~~

The outputs are "8", "8.46", and "8.4560". The method rounds for display and pads zeroes when needed.

Because toFixed returns a string, convert it back if a later calculation needs a number:

~~~js
const formatted = (4.5).toFixed(2);
const numericAgain = Number(formatted);

console.log(formatted);
console.log(typeof numericAgain);
~~~

## Set significant digits with toPrecision

toPrecision returns a string with a chosen number of significant digits:

~~~js
const measurement = 12.3456;

console.log(measurement.toPrecision(3));
console.log(measurement.toPrecision(5));
~~~

The outputs are "12.3" and "12.346". Significant digits count from the first non-zero digit, not only digits after the decimal point.

## Display exponential notation

toExponential returns a string in exponential notation. Its optional argument sets the number of digits after the decimal point:

~~~js
const distance = 12500;

console.log(distance.toExponential());
console.log(distance.toExponential(2));
~~~

Use it when a compact scientific-style display is useful.

## Check a number

Number.isInteger checks whether a value is an integer:

~~~js
console.log(Number.isInteger(7));
console.log(Number.isInteger(7.2));
~~~

Number.isFinite checks for a finite number. Number.isNaN specifically checks for NaN. Number.isSafeInteger checks whether an integer is exactly representable in the safe integer range:

~~~js
console.log(Number.isFinite(12));
console.log(Number.isFinite(Infinity));
console.log(Number.isNaN(Number("pear")));
console.log(Number.isSafeInteger(1200));
~~~

These checks do not implicitly convert strings:

~~~js
console.log(Number.isFinite("12"));
console.log(Number.isInteger("12"));
~~~

Convert first if the value is text, then validate it.

## Static methods belong to Number

Call validation and parse methods on Number:

~~~js
const whole = Number.parseInt("18 items", 10);
const decimal = Number.parseFloat("4.75 hours");

console.log(whole);
console.log(decimal);
console.log(Number.isInteger(whole));
~~~

Do not call Number.isInteger on a numeric variable. The method belongs to Number itself.

## Common mistakes

- Using parseInt when the entire text should be valid numeric input.
- Forgetting to provide a radix to parseInt for a known base.
- Treating toFixed or toPrecision output as a number. Both return strings.
- Calling Number.isFinite on a numeric string and expecting conversion.
- Confusing decimal places with significant digits.
- Assuming Number.parseFloat validates the entire string.

## Exercises with solutions

### Exercise 1 - Convert a whole numeric string

Convert " 64 " to a Number and print its type.

~~~js
const converted = Number(" 64 ");
console.log(converted);
console.log(typeof converted);
~~~

### Exercise 2 - Parse a measurement

Read 3.25 from the text "3.25kg".

~~~js
const weight = Number.parseFloat("3.25kg");
console.log(weight);
~~~

### Exercise 3 - Display two decimal places

Format 19.5 with exactly two decimal places.

~~~js
const displayPrice = (19.5).toFixed(2);
console.log(displayPrice);
~~~

### Exercise 4 - Validate a whole number

Convert the text "27" and check that it is an integer.

~~~js
const parsedCount = Number("27");
console.log(Number.isInteger(parsedCount));
~~~

## Coding challenges with solutions

### Challenge 1 - Validate a form value

Convert a text value into a number. Print a helpful result if it is not finite.

~~~js
const scoreText = "86.5";
const scoreValue = Number(scoreText);

if (Number.isFinite(scoreValue)) {
    console.log("Saved score:", scoreValue);
} else {
    console.log("Enter a valid score");
}
~~~

### Challenge 2 - Read a hexadecimal color channel

Convert the string "e4" from base 16 to decimal.

~~~js
const channelText = "e4";
const channelValue = Number.parseInt(channelText, 16);

console.log(channelValue);
~~~

### Challenge 3 - Format a small report

Create a string report that shows a rounded average with three significant digits.

~~~js
const completedTasks = 17;
const workDays = 6;
const averagePerDay = completedTasks / workDays;
const report = averagePerDay.toPrecision(3);

console.log("Average tasks per day:", report);
~~~

## Review

- Number converts a whole value, while parseInt and parseFloat read a numeric prefix.
- Give parseInt a radix when parsing a known base.
- toFixed, toPrecision, toExponential, and toString return strings.
- Use Number.isFinite, Number.isInteger, Number.isNaN, and Number.isSafeInteger to validate numeric values.
- Validate converted input before using it in calculations.

| [Previous: Work with JavaScript Numbers](034-work-with-javascript-numbers.md) | [Next: Understand JavaScript Number Properties](036-understand-javascript-number-properties.md) |
| --- | ---: |
## References

- [Number methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
