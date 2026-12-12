| [Previous: Understand JavaScript Data Types](011-understand-javascript-data-types.md) | [Next: Calculate with JavaScript Arithmetic Operators](013-calculate-with-javascript-arithmetic-operators.md) |
| --- | ---: |

# 012 - Combine Values with JavaScript Operators

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 011. You should know how to store values and recognize basic JavaScript data types.  
**Core idea:** Operators let a program calculate values, update variables, compare information, and combine conditions.

## What is an operator?

An operator is a symbol or keyword that performs an action on one or more values. The values it works with are called operands.

~~~js
const lessonCount = 4 + 2;
~~~

The `+` operator works with the values `4` and `2`. The result is `6`, which is assigned to `lessonCount`.

## Assignment stores and updates values

The single equals sign `=` assigns a value to a variable. It does not ask whether two values are equal.

~~~js
let completedLessons = 3;
completedLessons = 5;

console.log(completedLessons);
~~~

The second line replaces the value stored in `completedLessons`.

### Compound assignment operators

Compound assignment combines an operation with reassignment. For example, `score += 2` means `score = score + 2`.

~~~js
let score = 10;
score += 4;
score -= 1;
score *= 2;

console.log(score);
~~~

The score changes from `10` to `14`, then `13`, then `26`.

| Operator | Example | Equivalent idea |
| --- | --- | --- |
| `+=` | `total += 3` | Add 3 to the current total |
| `-=` | `total -= 3` | Subtract 3 from the current total |
| `*=` | `total *= 3` | Multiply the current total by 3 |
| `/=` | `total /= 3` | Divide the current total by 3 |
| `%=` | `total %= 3` | Store the remainder after division by 3 |
| `**=` | `total **= 3` | Raise the current total to a power |

These operators need a variable that can be reassigned, so examples that update a value use `let`.

## Arithmetic operators calculate with numbers

Arithmetic operators perform familiar math operations.

~~~js
const apples = 8;
const oranges = 5;

console.log(apples + oranges);
console.log(apples - oranges);
console.log(apples * oranges);
console.log(apples / oranges);
console.log(apples % oranges);
console.log(apples ** 2);
~~~

The operators are addition `+`, subtraction `-`, multiplication `*`, division `/`, remainder `%`, and exponentiation `**`. The remainder operator gives what is left after division. For example, `8 % 5` is `3`.

### Increment and decrement

The increment operator `++` adds one to a variable. The decrement operator `--` subtracts one.

~~~js
let pageNumber = 1;
pageNumber++;
console.log(pageNumber);

pageNumber--;
console.log(pageNumber);
~~~

The first log is `2`, and the second is `1`. These operators change the variable, so they cannot be used to update a `const` binding.

When `++` or `--` appears before or after a variable inside a larger expression, the order affects the value of that expression. For now, use them on their own line when you only want to change a counter. That keeps the result easy to read.

## The plus operator also joins strings

When `+` is used with strings, it joins the text. This is called concatenation.

~~~js
const firstName = "Mira";
const lastName = "Shah";
const fullName = firstName + " " + lastName;

console.log(fullName);
~~~

The result is `Mira Shah`. You can use `+=` to add more text to a string stored in a `let` variable.

~~~js
let announcement = "New lesson: ";
announcement += "operators";

console.log(announcement);
~~~

### Combining text and numbers

If one side of `+` is a string, JavaScript joins the values as text.

~~~js
const numericTotal = 4 + 6;
const textTotal = "4" + 6;
const label = "Lessons: " + 6;

console.log(numericTotal);
console.log(textTotal);
console.log(label);
~~~

The results are `10`, `46`, and `Lessons: 6`. The first expression adds two numbers. The other expressions produce strings. Keep track of the value types when using `+` so text joining does not surprise you.

## Comparison operators produce booleans

Comparison operators test a relationship between two values. The result is always `true` or `false`.

~~~js
const completed = 7;

console.log(completed > 5);
console.log(completed < 5);
console.log(completed >= 7);
console.log(completed <= 6);
~~~

The operators are greater than `>`, less than `<`, greater than or equal to `>=`, and less than or equal to `<=`.

### Equality and strict equality

Use `===` to test whether values have both the same value and the same type. Use `!==` to test whether either the value or type differs.

~~~js
console.log(5 === 5);
console.log(5 === "5");
console.log(5 !== "5");
~~~

The results are `true`, `false`, and `true`. JavaScript also has `==` and `!=`, which can convert values before comparing them. That behavior can be surprising, so prefer `===` and `!==` in beginner code.

~~~js
console.log(5 == "5");
console.log(5 === "5");
~~~

The first result is `true` because `==` converts one value. The second is `false` because the types differ. Use strict equality unless you have a clear reason to request conversion.

## Logical operators combine boolean checks

Logical operators let a program combine or reverse boolean values.

| Operator | Meaning | Example idea |
| --- | --- | --- |
| `&&` | AND, both sides must be true | Has a ticket and is old enough |
| `||` | OR, at least one side must be true | Is a member or has an invitation |
| `!` | NOT, reverses a boolean | Is not signed in |

~~~js
const hasAccount = true;
const hasVerifiedEmail = false;

console.log(hasAccount && hasVerifiedEmail);
console.log(hasAccount || hasVerifiedEmail);
console.log(!hasAccount);
~~~

The results are `false`, `true`, and `false`. `&&` and `||` can stop as soon as the result is known, so they are often used to guard an action.

~~~js
const isSignedIn = true;
const hasPermission = true;

if (isSignedIn && hasPermission) {
    console.log("Access granted");
}
~~~

The `if` syntax is introduced in a later chapter. Here it shows a common use for a logical expression.

## Parentheses make calculation order clear

When an expression has several operators, JavaScript follows precedence rules. Multiplication happens before addition, just as in ordinary math.

~~~js
const firstResult = 4 + 3 * 2;
const secondResult = (4 + 3) * 2;

console.log(firstResult);
console.log(secondResult);
~~~

The first result is `10` because multiplication happens first. The second result is `14` because parentheses tell JavaScript to add first.

Use parentheses to make the intended order visible, even when you already know the precedence rules.

~~~js
const averageScore = (8 + 9 + 10) / 3;
console.log(averageScore);
~~~

## Use the conditional operator for a short choice

The conditional operator `? :` chooses between two values based on a condition. It is sometimes called the ternary operator because it uses three parts.

~~~js
const hasPassed = true;
const resultMessage = hasPassed ? "Passed" : "Try again";

console.log(resultMessage);
~~~

The expression before `?` is checked. If it is true, the value before `:` is used. Otherwise, the value after `:` is used. For complicated decisions, a normal `if` statement is easier to read and will be covered later.

## Practice checks

1. Explain what the `=` operator does.
2. Predict the result of `12 % 5`.
3. Explain the difference between `/` and `%`.
4. Rewrite `points = points + 3` using a compound assignment operator.
5. Predict the result of `"7" + 2` and explain why it is a string.
6. Predict the result of `7 + 2`.
7. Explain why `===` is usually safer than `==` for beginners.
8. Choose an operator for checking whether a value is at least 10.
9. Explain what `&&` requires from its two conditions.
10. Explain what `||` requires for its result to be true.
11. Predict the result of `!false`.
12. Use parentheses to make `6 + 2 * 4` add before multiplying.
13. Describe what `++` does to a variable.
14. Identify the condition and the two choices in a ternary expression.

## Exercises

1. Calculate the sum, difference, product, quotient, and remainder for two chosen numbers.
2. Raise a number to the third power with the exponentiation operator.
3. Start a counter at 0, increment it twice, and log its value after each change.
4. Start a message in a `let` variable and append another phrase using `+=`.
5. Join a first name, a space, and a last name with `+`.
6. Compare two ages with `>`, `<`, `>=`, and `<=`, then log each result.
7. Compare the number `12` with the string `"12"` using both `==` and `===`.
8. Create two boolean values and log the result of using `&&`, `||`, and `!` with them.
9. Calculate a total with more than one arithmetic operator, then use parentheses to change its order.
10. Use a ternary expression to choose a message based on a boolean value.
11. Inspect a mixed expression containing a number and a string. Identify which `+` operations add and which concatenate.
12. Rewrite three ordinary update assignments with `+=`, `-=`, or `*=`.

## Coding challenges

### Challenge 1 - Study session totals

Store the number of lessons completed on Monday, Tuesday, and Wednesday. Calculate the total and the daily average. Use parentheses where they help make the calculation easy to read.

### Challenge 2 - Reading progress label

Store a completed page count and a total page count. Calculate the percentage as a number, compare the counts to decide whether reading is complete, and use a ternary expression to create a short status message.

### Challenge 3 - Access check

Create boolean values for whether a learner is signed in, has verified an email, and has a valid invitation. Use logical operators to express that access requires sign-in plus either a verified email or an invitation. Log the result.

### Challenge 4 - Spot the type change

Write a program that calculates two numbers, then joins a number with a text label. Log each result and its `typeof` value. Explain why the plus operator behaves differently in the two expressions.

## Quick review

- `=` assigns a value, while comparison operators test values.
- Arithmetic operators calculate with numbers. `%` returns a remainder.
- `+` adds numbers or joins strings. A string operand can make the result text.
- Compound assignment updates a variable using its current value.
- Comparisons return booleans. Prefer `===` and `!==` for equality checks.
- `&&`, `||`, and `!` combine or reverse boolean checks.
- Parentheses show the intended order of operations.
- The conditional operator selects one of two values from a condition.

| [Previous: Understand JavaScript Data Types](011-understand-javascript-data-types.md) | [Next: Calculate with JavaScript Arithmetic Operators](013-calculate-with-javascript-arithmetic-operators.md) |
| --- | ---: |
## References

- [Expressions and operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators)
