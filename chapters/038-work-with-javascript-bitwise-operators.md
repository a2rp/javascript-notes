| [Previous: Use the JavaScript Number Reference](037-use-the-javascript-number-reference.md) | [Next: Work with JavaScript BigInt Values](039-work-with-javascript-bigint-values.md) |
| --- | ---: |

# 038 - Work with JavaScript Bitwise Operators

**Course section:** JavaScript numbers  
**Prerequisites:** Chapters 001 to 037. You should know binary numbers, comparisons, and ordinary arithmetic.  
**Core idea:** Bitwise operators compare or shift the binary bits of integer values.

## Read a binary number

Binary uses only the digits 0 and 1. Each position represents a power of 2:

| Binary place | Value |
| --- | ---: |
| rightmost | 1 |
| next | 2 |
| next | 4 |
| next | 8 |

For example, binary 0101 represents 5 because its 4 and 1 places are on:

~~~js
console.log(0b0101);
console.log((5).toString(2));
~~~

## Bitwise operators

| Operator | Name | What it does |
| --- | --- | --- |
| & | AND | A result bit is 1 when both input bits are 1 |
| \| | OR | A result bit is 1 when either input bit is 1 |
| ^ | XOR | A result bit is 1 when the input bits differ |
| ~ | NOT | Flips the bits |
| << | Left shift | Shifts bits left and fills from the right with zeroes |
| >> | Sign-propagating right shift | Shifts bits right while keeping the sign |
| >>> | Zero-fill right shift | Shifts bits right and fills from the left with zeroes |

Bitwise expressions use 32-bit integer operations for Number values. The value is converted before the operation and the result is converted back to a Number.

## AND, OR, and XOR

For each bit position, compare the matching bits:

~~~js
console.log(5 & 3);
console.log(5 | 3);
console.log(5 ^ 3);
~~~

In binary, 5 is 0101 and 3 is 0011:

| Operation | Binary result | Decimal result |
| --- | --- | ---: |
| 0101 & 0011 | 0001 | 1 |
| 0101 \| 0011 | 0111 | 7 |
| 0101 ^ 0011 | 0110 | 6 |

## Flip bits with NOT

The ~ operator flips every bit in the 32-bit signed representation:

~~~js
console.log(~5);
console.log(~0);
~~~

The result may look surprising because the bits include a sign representation. For 32-bit signed integers, ~x is equivalent to -x - 1.

~~~js
const value = 12;
console.log(~value === -value - 1);
~~~

## Shift bits

Left shift moves bits toward higher places:

~~~js
console.log(5 << 1);
console.log(5 << 2);
~~~

For small non-negative values, shifting left by one often has the same result as multiplying by 2. A shift by two moves two places.

The signed right shift moves bits toward lower places and keeps the sign bit:

~~~js
console.log(20 >> 2);
console.log(-20 >> 2);
~~~

The unsigned right shift fills from the left with zeroes:

~~~js
console.log(20 >>> 2);
console.log(-20 >>> 2);
~~~

For negative values, >>> produces a large non-negative result because it treats the 32-bit pattern as unsigned.

## Use bit flags for compact options

A bit flag assigns one bit to each yes-or-no option:

~~~js
const READ = 1;
const WRITE = 2;
const SHARE = 4;

const access = READ | SHARE;

console.log(access);
console.log((access & READ) !== 0);
console.log((access & WRITE) !== 0);
~~~

Use OR to combine flags and AND to check whether a flag is present:

~~~js
let settings = READ;
settings |= WRITE;
settings &= ~READ;

console.log((settings & WRITE) !== 0);
console.log((settings & READ) !== 0);
~~~

Bit flags are a specialized technique. For everyday application state, ordinary booleans and sets are often easier to read.

## Bitwise assignment operators

The assignment forms update a variable using a bitwise operation:

~~~js
let value = 6;

value &= 3;
console.log(value);

value |= 8;
console.log(value);

value ^= 2;
console.log(value);
~~~

Related shift assignments are <<=, >>=, and >>>=.

## Bitwise operators are not logical operators

Logical operators work with truthy and falsy values and short-circuit. Bitwise operators work on 32-bit integer bits:

~~~js
console.log(true && false);
console.log(5 & 3);
~~~

Use && and || for conditions. Use & and | only when working with bit patterns.

## Common mistakes

- Confusing single-character bitwise operators with logical operators such as && and ||.
- Expecting Number bitwise operators to preserve arbitrary large integers.
- Forgetting that regular Number values are converted to 32-bit integers for bitwise operations.
- Assuming >>> preserves a negative sign. It fills with zeroes and returns a non-negative value.
- Using bitwise operations in ordinary app logic when booleans are clearer.
- Forgetting operator precedence. Add parentheses when the intended order should be explicit.

## Exercises with solutions

### Exercise 1 - Apply AND

Find the result of 12 AND 10.

~~~js
console.log(12 & 10);
~~~

The result is 8 because binary 1100 AND 1010 is 1000.

### Exercise 2 - Combine flags

Combine flags 1 and 8 with OR.

~~~js
console.log(1 | 8);
~~~

The result is 9.

### Exercise 3 - Check a flag

Check whether the SHARE flag is active.

~~~js
const READ = 1;
const SHARE = 4;
const activeOptions = READ | SHARE;

console.log((activeOptions & SHARE) !== 0);
~~~

### Exercise 4 - Shift a value

Shift 3 left by two places.

~~~js
console.log(3 << 2);
~~~

The result is 12.

## Coding challenges with solutions

### Challenge 1 - Store and inspect preferences

Represent dark mode, compact mode, and notifications with separate bit flags, then check which settings are active.

~~~js
const DARK_MODE = 1;
const COMPACT_MODE = 2;
const NOTIFICATIONS = 4;

const preferences = DARK_MODE | NOTIFICATIONS;
const darkModeEnabled = (preferences & DARK_MODE) !== 0;
const compactModeEnabled = (preferences & COMPACT_MODE) !== 0;
const notificationsEnabled = (preferences & NOTIFICATIONS) !== 0;

console.log(darkModeEnabled);
console.log(compactModeEnabled);
console.log(notificationsEnabled);
~~~

### Challenge 2 - Toggle one option

Toggle the compact-mode bit without changing the other flags.

~~~js
const COMPACT_MODE = 2;
let preferences = 5;

preferences ^= COMPACT_MODE;
console.log(preferences);

preferences ^= COMPACT_MODE;
console.log(preferences);
~~~

XOR flips only the selected bit when the flag contains one distinct bit.

### Challenge 3 - Read a four-bit value

Keep only the lowest four bits of a number.

~~~js
const inputValue = 45;
const lowestFourBits = inputValue & 0b1111;

console.log(lowestFourBits);
~~~

45 is binary 101101. Keeping the final four bits gives 1101, which is 13.

## Review

- Bitwise operators operate on 32-bit integer representations of Number values.
- AND, OR, and XOR combine bits in different ways.
- NOT flips bits, while shifts move bits.
- >>> fills with zeroes and does not preserve a negative sign.
- Bit flags can combine independent on-or-off settings.

| [Previous: Use the JavaScript Number Reference](037-use-the-javascript-number-reference.md) | [Next: Work with JavaScript BigInt Values](039-work-with-javascript-bigint-values.md) |
| --- | ---: |
## References

- [Bitwise operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators#bitwise_operators)
