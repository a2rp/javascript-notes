| [Previous: Understand JavaScript Number Properties](036-understand-javascript-number-properties.md) | [Next: Work with JavaScript Bitwise Operators](038-work-with-javascript-bitwise-operators.md) |
| --- | ---: |

# 037 - Use the JavaScript Number Reference

**Course section:** JavaScript numbers  
**Prerequisites:** Chapters 001 to 036. You should know number conversion, formatting, validation, and Number properties.  
**Core idea:** Use a number reference as a quick guide to the right method or constant, and confirm the value it returns.

## Decide what you need

Before choosing a method, describe the task:

- Convert a complete text value to a number.
- Read a numeric prefix from formatted text.
- Check whether a value is an integer, finite, or safely represented.
- Format a numeric value for display.
- Read a limit or special Number value.

Then pick the operation that matches the expected result.

## Convert text to numbers

| Operation | Result | Good fit |
| --- | --- | --- |
| Number(value) | Number or NaN | The entire value should be numeric |
| Number.parseInt(value, radix) | Integer or NaN | Read an integer prefix, such as a base-16 value |
| Number.parseFloat(value) | Number or NaN | Read a decimal prefix |

~~~js
console.log(Number("42"));
console.log(Number("42px"));
console.log(Number.parseInt("42px", 10));
console.log(Number.parseFloat("3.75kg"));
~~~

Number("42px") returns NaN because the whole string is not numeric. The parse methods read a valid numeric prefix. Do not use prefix parsing as input validation when the complete input must be valid.

## Validate numeric values

| Check | true means |
| --- | --- |
| Number.isFinite(value) | The value is a finite number |
| Number.isInteger(value) | The value is an integer |
| Number.isNaN(value) | The value is NaN |
| Number.isSafeInteger(value) | The value is an exactly safe integer |

~~~js
const amount = Number("25.5");

console.log(Number.isFinite(amount));
console.log(Number.isInteger(amount));
console.log(Number.isNaN(amount));
~~~

These Number checks do not convert strings automatically.

## Format values for display

| Method | What it returns |
| --- | --- |
| value.toString(radix) | A string in the selected base |
| value.toFixed(digits) | A string with a fixed number of decimal places |
| value.toPrecision(digits) | A string with a fixed number of significant digits |
| value.toExponential(digits) | A string in exponential notation |
| value.toLocaleString(locale, options) | A locale-formatted string |

~~~js
const attendance = 0.875;

console.log((42).toString(2));
console.log(attendance.toFixed(1));
console.log(attendance.toPrecision(2));
console.log((1234567.89).toLocaleString("en-IN"));
~~~

Formatting methods return strings. Keep the original numeric value for calculations.

## Display currency with locale settings

toLocaleString can format a number using a locale and currency:

~~~js
const amount = 1234.5;
const displayAmount = amount.toLocaleString("en-IN", {
    style: "currency",
    currency: "INR",
});

console.log(displayAmount);
~~~

The exact display depends on the runtime's locale data. Use the raw numeric value for arithmetic and format it only when presenting it.

## Look up Number properties

| Property | Use |
| --- | --- |
| Number.EPSILON | A small floating-point comparison scale near 1 |
| Number.MAX_VALUE | Largest finite positive Number |
| Number.MIN_VALUE | Smallest positive Number above zero |
| Number.MAX_SAFE_INTEGER | Largest exactly safe integer |
| Number.MIN_SAFE_INTEGER | Smallest exactly safe integer |
| Number.POSITIVE_INFINITY | Positive infinite value |
| Number.NEGATIVE_INFINITY | Negative infinite value |
| Number.NaN | Special not-a-number value |

~~~js
console.log(Number.MAX_SAFE_INTEGER);
console.log(Number.isSafeInteger(120));
console.log(Number.isFinite(Number.MAX_VALUE));
~~~

Remember that Number.MIN_VALUE is positive and close to zero. It is not the smallest signed number.

## Properties and methods are different

Properties are read without parentheses. Methods are called with parentheses:

~~~js
const current = 27;

console.log(Number.MAX_VALUE);
console.log(current.toFixed(1));
console.log(Number.isInteger(current));
~~~

Number.MAX_VALUE is a property. toFixed and Number.isInteger are methods.

## A compact lookup routine

Use this order when you are unsure which number operation to pick:

1. Decide whether you need a number or display text.
2. Convert input deliberately.
3. Validate the converted number.
4. Perform calculations with numeric values.
5. Format only when showing the result.

~~~js
const input = "19.95";
const price = Number(input);

if (!Number.isFinite(price)) {
    console.log("Enter a valid price");
} else {
    const displayPrice = price.toLocaleString("en-IN", {
        style: "currency",
        currency: "INR",
    });

    console.log(displayPrice);
}
~~~

## Common mistakes

- Calling an instance method on Number when it belongs on a numeric value, or the reverse.
- Expecting Number.isFinite to convert a string.
- Using parseFloat when the whole string must be checked.
- Using toFixed output in later arithmetic without converting it back.
- Treating Number.MIN_VALUE as a negative boundary.
- Formatting a value before completing calculations.
- Assuming locale output is identical across every runtime.

## Exercises with solutions

### Exercise 1 - Choose a full conversion

Convert a complete string containing "58" and confirm the result is finite.

~~~js
const convertedValue = Number("58");
console.log(Number.isFinite(convertedValue));
~~~

### Exercise 2 - Choose an integer check

Check whether 12.5 is an integer.

~~~js
console.log(Number.isInteger(12.5));
~~~

### Exercise 3 - Choose a display method

Format 6.2 with three digits after the decimal point.

~~~js
console.log((6.2).toFixed(3));
~~~

### Exercise 4 - Choose a safe boundary

Check whether a user-provided identifier is safe to represent as a Number.

~~~js
const identifier = 345678;
console.log(Number.isSafeInteger(identifier));
~~~

## Coding challenges with solutions

### Challenge 1 - Build a validated quantity

Convert a text field to a number, require a finite non-negative integer, and print the result.

~~~js
const quantityInput = "12";
const quantity = Number(quantityInput);

if (!Number.isSafeInteger(quantity) || quantity < 0) {
    console.log("Enter a non-negative whole quantity");
} else {
    console.log("Quantity accepted:", quantity);
}
~~~

### Challenge 2 - Format a percentage

Convert a decimal ratio into a percentage string with one decimal place.

~~~js
const completionRatio = 0.836;
const percentage = (completionRatio * 100).toFixed(1) + "%";

console.log(percentage);
~~~

### Challenge 3 - Choose a locale display

Format an amount as Indian rupees while keeping the source value numeric.

~~~js
const accountBalance = 98765.432;
const balanceDisplay = accountBalance.toLocaleString("en-IN", {
    style: "currency",
    currency: "INR",
});

console.log(typeof accountBalance);
console.log(balanceDisplay);
~~~

## Review

- Choose a conversion method based on whether the full string or just a numeric prefix is expected.
- Use Number.isFinite, Number.isInteger, Number.isNaN, and Number.isSafeInteger for distinct checks.
- Formatting methods return strings.
- Read Number constants from Number.
- Convert, validate, calculate, and then format for display.

| [Previous: Understand JavaScript Number Properties](036-understand-javascript-number-properties.md) | [Next: Work with JavaScript Bitwise Operators](038-work-with-javascript-bitwise-operators.md) |
| --- | ---: |
## References

- [Number reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
