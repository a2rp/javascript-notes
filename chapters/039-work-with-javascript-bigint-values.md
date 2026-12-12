| [Previous: Work with JavaScript Bitwise Operators](038-work-with-javascript-bitwise-operators.md) | [Next: Build Reusable JavaScript Functions](040-build-reusable-javascript-functions.md) |
| --- | ---: |

# 039 - Work with JavaScript BigInt Values

**Course section:** JavaScript numbers  
**Prerequisites:** Chapters 001 to 038. You should know Number values, safe integer limits, arithmetic, comparisons, and bitwise operators.  
**Core idea:** BigInt stores whole numbers that need more precision than the safe integer range of Number.

## Why BigInt exists

Number uses floating-point representation. It cannot exactly represent every integer beyond Number.MAX_SAFE_INTEGER:

~~~js
const firstLargeNumber = 9007199254740992;
const secondLargeNumber = 9007199254740993;

console.log(firstLargeNumber === secondLargeNumber);
~~~

The comparison can be true because those integer literals cannot both be represented distinctly as Number values.

BigInt represents integers with arbitrary precision, limited by available memory:

~~~js
const firstExactInteger = 9007199254740992n;
const secondExactInteger = 9007199254740993n;

console.log(firstExactInteger === secondExactInteger);
~~~

The n suffix makes an integer literal a BigInt.

## Create BigInt values

Use the n suffix for a literal or pass an integer string to BigInt:

~~~js
const population = 12345678901234567890n;
const accountId = BigInt("12345678901234567890");

console.log(population);
console.log(accountId);
console.log(typeof population);
~~~

The type is "bigint". Strings are useful when a large integer comes from text because the digits can be parsed without first losing precision as a Number.

BigInt also accepts base-prefixed integer strings:

~~~js
console.log(BigInt("0xff"));
console.log(BigInt("0b1010"));
~~~

## Use whole numbers only

BigInt does not represent fractional values:

~~~js
const whole = 15n;
console.log(whole);
~~~

The literal 1.5n is invalid. BigInt(1.5) also throws an error because the Number has a fractional part.

~~~js
console.log(BigInt(8));
~~~

Convert an integer Number only when you know it is already exact. To safely create a very large BigInt, prefer a string or an n-suffixed literal.

## Calculate with BigInt

BigInt supports integer arithmetic such as addition, subtraction, multiplication, division, remainder, and exponentiation:

~~~js
const startingValue = 9007199254740993n;
const increasedValue = startingValue + 7n;
const product = 12n * 4n;
const remainder = 17n % 5n;
const power = 3n ** 4n;

console.log(increasedValue);
console.log(product);
console.log(remainder);
console.log(power);
~~~

Division drops the fractional part and truncates toward zero:

~~~js
console.log(17n / 5n);
console.log(-17n / 5n);
~~~

The results are 3n and -3n. BigInt division does not create a decimal.

## Do not mix BigInt and Number in arithmetic

Arithmetic between a BigInt and a Number throws a TypeError:

~~~js
const largeTotal = 10n;
const smallCount = 5;

// This would throw:
// const result = largeTotal + smallCount;
~~~

Convert explicitly when it is safe and appropriate:

~~~js
const largeTotal = 10n;
const smallCount = 5;
const result = largeTotal + BigInt(smallCount);

console.log(result);
~~~

When converting a BigInt to Number, precision can be lost if the value is outside the safe integer range:

~~~js
const exactId = 9007199254740993n;
const approximateId = Number(exactId);

console.log(approximateId);
~~~

Avoid this conversion when exactness matters.

## Compare BigInt values

Relational comparisons can compare BigInt and Number values, but strict equality checks both value and type:

~~~js
console.log(10n > 5);
console.log(10n === 10);
console.log(10n == 10);
~~~

The results are true, false, and true. Prefer keeping values of one type in a calculation rather than relying on loose equality.

## Use bitwise operations

BigInt supports bitwise AND, OR, XOR, and NOT with other BigInt values:

~~~js
const leftBits = 5n;
const rightBits = 3n;

console.log(leftBits & rightBits);
console.log(leftBits | rightBits);
console.log(leftBits ^ rightBits);
console.log(~leftBits);
~~~

For shifts, both the value and shift amount must be BigInt. BigInt supports left shift and signed right shift. It does not support unsigned right shift:

~~~js
console.log(10n << 2n);
console.log(10n >> 1n);
~~~

## Convert BigInt for display or APIs

toString returns a decimal string by default. It can also display another base:

~~~js
const largeValue = 12345678901234567890n;

console.log(largeValue.toString());
console.log(largeValue.toString(16));
~~~

JSON.stringify cannot directly serialize a BigInt:

~~~js
const record = { id: 12n };

// JSON.stringify(record) throws a TypeError.
~~~

If an API accepts identifiers as text, convert the BigInt to a string intentionally:

~~~js
const recordForJson = { id: 12n.toString() };
console.log(JSON.stringify(recordForJson));
~~~

The JSON value is a string, which preserves all digits.

## Know where BigInt does not fit

- BigInt cannot represent decimals.
- BigInt cannot be mixed with Number in arithmetic.
- Math methods such as Math.sqrt do not accept BigInt.
- JSON.stringify needs BigInt values converted or handled explicitly.
- Number conversion can lose precision for a large BigInt.

Use Number for normal calculations with decimals and ordinary-sized values. Use BigInt only when exact large integers are required.

## Common mistakes

- Forgetting the n suffix on a BigInt literal.
- Adding a BigInt to a Number without conversion.
- Expecting BigInt division to return a decimal.
- Converting a large Number to BigInt after its digits have already lost precision.
- Converting a BigInt to Number and assuming all digits stay exact.
- Passing BigInt directly to JSON.stringify.
- Trying to use Math functions or unsigned right shift with BigInt.

## Exercises with solutions

### Exercise 1 - Create a large exact identifier

Create an identifier larger than the safe Number range and print its type.

~~~js
const exactIdentifier = 9007199254740993n;

console.log(exactIdentifier);
console.log(typeof exactIdentifier);
~~~

### Exercise 2 - Add BigInt values

Add 25n and 75n.

~~~js
console.log(25n + 75n);
~~~

### Exercise 3 - Divide and keep the remainder

Divide 29n by 6n and print both the whole-number quotient and remainder.

~~~js
const quotient = 29n / 6n;
const remainder = 29n % 6n;

console.log(quotient);
console.log(remainder);
~~~

### Exercise 4 - Preserve a BigInt in JSON

Store a BigInt identifier as a string before serializing it.

~~~js
const userData = { id: 98765432109876543210n.toString() };
console.log(JSON.stringify(userData));
~~~

## Coding challenges with solutions

### Challenge 1 - Add large account balances

Read two large whole-number strings as BigInt and calculate their total.

~~~js
const firstBalance = BigInt("9007199254740993");
const secondBalance = BigInt("9007199254740999");
const combinedBalance = firstBalance + secondBalance;

console.log(combinedBalance.toString());
~~~

### Challenge 2 - Split a large quantity into groups

Calculate the number of complete groups and remaining items.

~~~js
const totalItems = 10000000000000000007n;
const groupSize = 12n;
const completeGroups = totalItems / groupSize;
const leftoverItems = totalItems % groupSize;

console.log("Groups:", completeGroups.toString());
console.log("Left over:", leftoverItems.toString());
~~~

### Challenge 3 - Compare a BigInt threshold

Check whether a large exact counter has reached a BigInt threshold.

~~~js
const totalViews = 900719925474099300n;
const milestone = 900719925474099000n;

if (totalViews >= milestone) {
    console.log("Milestone reached");
} else {
    console.log("Keep going");
}
~~~

## Review

- Add n to integer literals or use BigInt with an integer string.
- BigInt is for exact integer arithmetic beyond Number's safe range.
- Keep BigInt and Number separate in arithmetic.
- BigInt division truncates and cannot produce a decimal.
- Convert to a string for JSON or text output when exact digits must be preserved.

| [Previous: Work with JavaScript Bitwise Operators](038-work-with-javascript-bitwise-operators.md) | [Next: Build Reusable JavaScript Functions](040-build-reusable-javascript-functions.md) |
| --- | ---: |
## References

- [BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)
