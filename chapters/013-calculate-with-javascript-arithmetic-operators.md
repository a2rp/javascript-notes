| [Previous: Combine Values with JavaScript Operators](012-combine-values-with-javascript-operators.md) | [Next: Store Calculation Results with Assignment Operators](014-store-calculation-results-with-assignment-operators.md) |
| --- | ---: |

# 013 - Calculate with JavaScript Arithmetic Operators

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 012. You should know how values and operators work.  
**Core idea:** Arithmetic operators calculate with numeric values, while parentheses and precedence rules determine the order of each calculation.

## Values, operators, and expressions

An arithmetic expression combines values with operators to produce a result. The values used by an operator are called operands.

~~~js
const totalMinutes = 45 + 30;
console.log(totalMinutes);
~~~

`45` and `30` are operands. The plus sign is the operator. Together, they form an expression whose result is `75`.

You can calculate with literal values, variables, or larger expressions.

~~~js
const readingMinutes = 40;
const reviewMinutes = 15;
const sessionMinutes = readingMinutes + reviewMinutes;
const totalWithBreak = (readingMinutes + reviewMinutes) + 10;

console.log(sessionMinutes);
console.log(totalWithBreak);
~~~

## Addition and subtraction

The addition operator `+` adds numbers. The subtraction operator `-` takes the second number away from the first.

~~~js
const morningPages = 18;
const eveningPages = 12;

const pagesRead = morningPages + eveningPages;
const pagesRemaining = 50 - pagesRead;

console.log(pagesRead);
console.log(pagesRemaining);
~~~

The learner read `30` pages and has `20` pages remaining.

## Multiplication and division

The multiplication operator `*` multiplies numbers. The division operator `/` divides the left value by the right value.

~~~js
const notebooks = 4;
const pagesPerNotebook = 80;
const pageCapacity = notebooks * pagesPerNotebook;

const sharedPages = 96;
const learners = 3;
const pagesPerLearner = sharedPages / learners;

console.log(pageCapacity);
console.log(pagesPerLearner);
~~~

JavaScript division can produce a decimal result. For example, `5 / 2` is `2.5`. It does not automatically round down to a whole number.

~~~js
const halfOfFive = 5 / 2;
console.log(halfOfFive);
~~~

## Remainder with the percent operator

The remainder operator `%` returns what remains after division. It is useful for questions like whether a number divides evenly into groups.

~~~js
const pages = 23;
const pagesPerGroup = 5;
const leftoverPages = pages % pagesPerGroup;

console.log(leftoverPages);
~~~

The result is `3`, because four groups of five use twenty pages and three remain. When the remainder is `0`, the value divides evenly.

~~~js
const totalPages = 24;
console.log(totalPages % 6);
~~~

The result is `0`, so 24 can be split evenly into groups of 6.

## Exponentiation raises a number to a power

The exponentiation operator `**` raises the value on the left to the power on the right.

~~~js
const squareOfFive = 5 ** 2;
const cubeOfThree = 3 ** 3;

console.log(squareOfFive);
console.log(cubeOfThree);
~~~

The results are `25` and `27`. A square uses a power of 2. A cube uses a power of 3.

The `Math.pow()` method can perform the same kind of calculation:

~~~js
const sameSquare = Math.pow(5, 2);
console.log(sameSquare);
~~~

The `**` operator is usually easier to read for a simple power.

## Increment and decrement by one

The increment operator `++` adds one to a variable. The decrement operator `--` subtracts one.

~~~js
let currentPage = 1;
currentPage++;
console.log(currentPage);

currentPage--;
console.log(currentPage);
~~~

The first log shows `2`, and the second shows `1`. Since these operators update a variable, use `let` for the value being changed.

For now, put `++` or `--` on its own line. When placed inside a larger expression, putting the operator before or after the variable changes whether the expression uses the old value or the updated value. Keeping the update separate avoids confusion.

~~~js
let visits = 2;
visits++;

const message = "Visits so far: " + visits;
console.log(message);
~~~

## Division by zero and special number results

Dividing a regular number by zero does not throw a division error in JavaScript. It produces `Infinity` or `-Infinity`, depending on the sign of the number.

~~~js
console.log(10 / 0);
console.log(-10 / 0);
~~~

The results are `Infinity` and `-Infinity`. An expression such as `0 / 0` produces `NaN`, which means the result is not a usable number.

~~~js
const invalidResult = 0 / 0;
console.log(invalidResult);
console.log(Number.isNaN(invalidResult));
~~~

`Number.isNaN()` checks whether the value is `NaN`.

## Decimal calculations and precision

Computers represent many decimal numbers using a binary floating-point format. As a result, some decimal calculations have a tiny rounding difference.

~~~js
const change = 0.1 + 0.2;
console.log(change);
~~~

The displayed result may be `0.30000000000000004` instead of exactly `0.3`. This is normal for floating-point arithmetic. For a display that needs a fixed number of decimal places, use a number formatting method later in your learning. For basic comparisons involving money, avoid relying on exact decimal equality.

## Operator precedence sets calculation order

When an expression has multiple operators, JavaScript follows precedence rules. Multiplication and division happen before addition and subtraction.

~~~js
const result = 100 + 50 * 3;
console.log(result);
~~~

The result is `250`, because `50 * 3` is calculated first, then `100` is added.

Parentheses make a different order explicit:

~~~js
const changedOrder = (100 + 50) * 3;
console.log(changedOrder);
~~~

Now the addition happens first, so the result is `450`.

When operators have the same precedence, many arithmetic operations are evaluated from left to right.

~~~js
const leftToRight = 24 / 4 * 3;
console.log(leftToRight);
~~~

The result is `18`: JavaScript divides 24 by 4, then multiplies the result by 3. Add parentheses when they make the intended order easier to understand.

~~~js
const clearCalculation = (24 / 4) * 3;
console.log(clearCalculation);
~~~

## Combine arithmetic with stored values

Arithmetic expressions often use values from variables. Store intermediate results when that makes a calculation easier to explain.

~~~js
const bookPrice = 12;
const bookCount = 3;
const subtotal = bookPrice * bookCount;
const deliveryFee = 4;
const orderTotal = subtotal + deliveryFee;

console.log(subtotal);
console.log(orderTotal);
~~~

The subtotal is `36`, and the total with delivery is `40`. Clear names help readers understand the calculation without decoding one long expression.

## Practice checks

1. Identify the operands and operator in `14 + 6`.
2. Predict the result of `20 - 8`.
3. Predict the result of `7 * 6`.
4. Explain why `5 / 2` produces a decimal.
5. Predict the remainder of `17 % 4`.
6. Explain what a remainder of `0` tells you about a division.
7. Predict the result of `4 ** 3`.
8. Describe what `++` does to a variable.
9. Explain why an incremented variable needs to be declared with `let` if it changes.
10. Predict the result of `100 + 50 * 3`.
11. Add parentheses to make the addition happen first in `100 + 50 * 3`.
12. Predict the result of `24 / 4 * 3` using left-to-right evaluation.
13. Explain what `Infinity` and `NaN` represent in arithmetic results.
14. Explain why `0.1 + 0.2` may not equal exactly `0.3`.

## Exercises

1. Add two numbers stored in variables and display the sum.
2. Subtract pages read from a total page count to calculate pages remaining.
3. Multiply a number of boxes by the items in each box.
4. Divide a group of items among several people and display the result.
5. Use `%` to calculate how many items are left after making full groups.
6. Use a remainder expression to check whether a chosen number divides evenly by another.
7. Calculate the square and cube of two different values with `**`.
8. Use `Math.pow()` to calculate a power and compare it with the `**` result.
9. Increment a counter twice and decrement it once, displaying the value after each step.
10. Calculate `100 + 50 * 3`, then add parentheses so the addition happens first.
11. Use variables for item price, item count, and delivery fee to calculate an order total.
12. Display the result of `0 / 0` and check it with `Number.isNaN()`.
13. Try `0.1 + 0.2` and describe the result you see.
14. Rewrite a long calculation as named intermediate values so each step is clear.

## Coding challenges

### Challenge 1 - Split a study plan

Store a total number of study minutes and a number of sessions. Calculate the minutes per session and the remainder. Display both so the learner can see whether the time splits evenly.

### Challenge 2 - Reading tracker

Store the total number of pages and the number of pages read per day. Calculate how many pages are left after a chosen number of days, then calculate the total reading days needed with `Math.ceil(totalPages / pagesPerDay)`. A partial final day counts as one whole day.

### Challenge 3 - Order calculator

Store a unit price, quantity, and delivery fee. Calculate the subtotal and total. Then add a discount amount and show the updated total using clear intermediate variables.

### Challenge 4 - Expression explorer

Write one expression with addition, subtraction, multiplication, and division. Log the result, then add parentheses to change the order. Explain which operations happen first in each version.

## Quick review

- `+`, `-`, `*`, and `/` add, subtract, multiply, and divide.
- `%` returns the remainder after division.
- `**` raises a value to a power.
- `++` and `--` update a variable by one.
- Division by zero can produce `Infinity`; `0 / 0` produces `NaN`.
- Floating-point calculations can have tiny precision differences.
- Multiplication and division happen before addition and subtraction.
- Parentheses make the desired order clear.

| [Previous: Combine Values with JavaScript Operators](012-combine-values-with-javascript-operators.md) | [Next: Store Calculation Results with Assignment Operators](014-store-calculation-results-with-assignment-operators.md) |
| --- | ---: |
## References

- [Arithmetic operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#arithmetic_operators)
