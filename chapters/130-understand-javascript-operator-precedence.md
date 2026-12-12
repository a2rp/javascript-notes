# Chapter 130 - Understand JavaScript Operator Precedence

| Previous | Next |
| --- | --- |
| [Choose JavaScript Operators](129-choose-javascript-operators.md) | [Build a Click Counter](131-build-a-click-counter.md) |

Operator precedence determines which operation happens first when an expression contains different operators. Parentheses can make the intended grouping explicit.

## Arithmetic precedence

Multiplication and division happen before addition and subtraction.

~~~js
console.log(2 + 3 * 4); // 14
console.log((2 + 3) * 4); // 20
~~~

Use parentheses when the expression would otherwise be easy to misread, even when the language's precedence is familiar.

## Comparison and logical precedence

~~~js
const allowed = age >= 18 && hasTicket;
~~~

The comparison is evaluated before logical AND. Parentheses can document each condition:

~~~js
const allowed = (age >= 18) && hasTicket;
~~~

Logical AND binds more tightly than logical OR. Group mixed conditions carefully:

~~~js
const canEnter = isMember || (hasPass && isOpen);
~~~

## Assignment and conditional expressions

~~~js
let score;
score = 4 + 6;

const label = score >= 10 ? "Complete" : "In progress";
~~~

The arithmetic is calculated before assignment. The conditional operator evaluates its condition and then chooses one branch. Complex nested conditional expressions are often clearer as `if...else` statements.

## Exponentiation groups from the right

~~~js
console.log(2 ** 3 ** 2); // 512, or 2 ** (3 ** 2)
~~~

Parenthesize if the grouping is not obvious:

~~~js
console.log((2 ** 3) ** 2); // 64
~~~

## Make precedence visible

~~~js
const total = (unitPrice * quantity) + shippingFee;
const isEligible = (age >= 18) && (hasConsent || isGuardian);
~~~

Readable grouping helps people review the same logic that JavaScript evaluates.

## Exercises with answers

1. **What does `2 + 3 * 4` evaluate to?**

   `14`, because multiplication occurs before addition.

2. **How can you make addition happen before multiplication in `(2 + 3) * 4`?**

   Parentheses group the addition first, producing `20`.

3. **How is `2 ** 3 ** 2` grouped?**

   As `2 ** (3 ** 2)`, which evaluates to `512`.

### Coding challenge with solution

Add a tax amount to the discounted subtotal. Use parentheses to show the intended order.

~~~js
function finalPrice(price, discountRate, taxRate) {
    const discountedPrice = price * (1 - discountRate);
    return discountedPrice * (1 + taxRate);
}

console.log(finalPrice(100, 0.1, 0.05)); // 94.5
~~~

| Previous | Next |
| --- | --- |
| [Choose JavaScript Operators](129-choose-javascript-operators.md) | [Build a Click Counter](131-build-a-click-counter.md) |
## References

- [Operator precedence](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_precedence)
