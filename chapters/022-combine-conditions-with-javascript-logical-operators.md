| [Previous: Work with Boolean Values in JavaScript](021-work-with-boolean-values-in-javascript.md) | [Next: Repeat Actions with JavaScript while Loops](023-repeat-actions-with-javascript-while-loops.md) |
| --- | ---: |

# 022 - Combine Conditions with JavaScript Logical Operators

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 021. You should know comparisons, booleans, and conditional statements.  
**Core idea:** Logical operators combine or reverse conditions so a program can make decisions from more than one boolean expression.

## Combine conditions

A comparison produces a boolean. Logical operators let you use one or more boolean expressions to describe a larger rule.

~~~js
const age = 24;
const hasPass = true;
const canEnter = age >= 18 && hasPass;

console.log(canEnter); // true
~~~

The person can enter only when both the age requirement and the pass requirement are true.

## Use AND when every condition must pass

The logical AND operator is written as `&&`. It evaluates to true only when both sides are truthy.

~~~js
const temperature = 22;
const isDry = true;

if (temperature >= 18 && isDry) {
    console.log("Good weather for a walk.");
} else {
    console.log("Choose an indoor activity.");
}
~~~

Both conditions must pass: the temperature must be at least 18 and the weather must be dry.

| Left condition | Right condition | Result of `&&` |
| --- | --- | --- |
| true | true | true |
| true | false | false |
| false | true | false |
| false | false | false |

## Use OR when either condition is enough

The logical OR operator is written as `||`. It evaluates to true when at least one side is truthy.

~~~js
const isWeekend = false;
const isPublicHoliday = true;

if (isWeekend || isPublicHoliday) {
    console.log("The office is closed.");
} else {
    console.log("The office is open.");
}
~~~

Only one of the conditions needs to be true for the closed message to run.

| Left condition | Right condition | Result of `||` |
| --- | --- | --- |
| true | true | true |
| true | false | true |
| false | true | true |
| false | false | false |

## Reverse a condition with NOT

The logical NOT operator is written as `!`. It reverses a truthy or falsy value and produces a boolean.

~~~js
const isMuted = false;

if (!isMuted) {
    console.log("Sound is on.");
} else {
    console.log("Sound is muted.");
}
~~~

Since `isMuted` is false, `!isMuted` is true and the first block runs.

~~~js
console.log(!true);   // false
console.log(!false);  // true
console.log(!0);      // true
console.log(!"");     // true
~~~

For a comparison, put `!` before the full expression or use the clear not-equal operator:

~~~js
const accountType = "guest";

console.log(!(accountType === "admin"));
console.log(accountType !== "admin");
~~~

Both expressions say the account type is not admin. The second form is often easier to read.

## Combine more than two conditions

You can chain logical operators to describe a rule with several requirements.

~~~js
const age = 30;
const hasValidId = true;
const accountIsActive = true;

const mayRentCar = age >= 25 && hasValidId && accountIsActive;

console.log(mayRentCar); // true
~~~

Every AND condition must be true. If any part is false, the full result is false.

You can also combine AND and OR. Use parentheses to show the intended grouping:

~~~js
const hasMemberCard = false;
const hasGuestPass = true;
const isWithMember = true;

const canUsePool = (hasMemberCard || hasGuestPass) && isWithMember;
console.log(canUsePool); // true
~~~

The person needs to have a member card or a guest pass, and must be with a member.

## Understand evaluation order

NOT runs before AND, and AND runs before OR. Parentheses make the order explicit and help readers see what the rule means.

~~~js
const isMember = true;
const hasCoupon = false;
const cartTotal = 80;

const getsDiscount = isMember || hasCoupon && cartTotal >= 50;
~~~

Here, the AND part is evaluated before OR. To make a different intention clear, group it:

~~~js
const getsDiscount = (isMember || hasCoupon) && cartTotal >= 50;
~~~

Now the customer must be a member or have a coupon, and the cart must total at least 50.

## Logical operators can return values

In JavaScript, `&&` and `||` do not always return the boolean values `true` or `false`. They return one of their operands.

With AND, JavaScript returns the first falsy operand, or the last operand if all are truthy:

~~~js
console.log("ready" && 12);  // 12
console.log(0 && "ready");   // 0
~~~

With OR, JavaScript returns the first truthy operand, or the last operand if all are falsy:

~~~js
console.log("" || "Guest");  // "Guest"
console.log("Asha" || "Guest"); // "Asha"
~~~

This behavior is sometimes used to provide a fallback value. For beginner condition checks, write comparisons that produce booleans so the logic is clear.

## Short-circuit evaluation

Logical operators evaluate only as much as needed to determine the result. With AND, if the left side is falsy, JavaScript skips the right side. With OR, if the left side is truthy, JavaScript skips the right side.

~~~js
const isSignedIn = false;

isSignedIn && console.log("Show the private dashboard.");
~~~

The message does not print because the left side is false. This pattern is concise, but an if statement may be clearer when the action is important or has multiple lines.

~~~js
if (isSignedIn) {
    console.log("Show the private dashboard.");
}
~~~

## Use nullish coalescing for missing values

The nullish coalescing operator, written as `??`, chooses a fallback only when the left value is `null` or `undefined`. It keeps valid values such as `0`, `false`, and an empty string.

~~~js
const savedVolume = 0;
const volume = savedVolume ?? 50;

console.log(volume); // 0
~~~

Using OR would treat zero as falsy and choose the fallback instead:

~~~js
const volumeWithOr = savedVolume || 50;
console.log(volumeWithOr); // 50
~~~

Choose `??` when only missing values should trigger the fallback. Choose `||` when any falsy value should trigger it.

## Avoid mixing ?? with && or ||

JavaScript requires parentheses when you combine `??` directly with `&&` or `||`. Parentheses also make the decision easier to understand.

~~~js
const preferredName = null;
const fallbackName = "Guest";
const displayName = preferredName ?? fallbackName;
~~~

Keep these operators in separate expressions until you are comfortable with their behavior.

## Common mistakes

- Using `&&` when either condition should be enough. Use `||` for an either-or rule.
- Using `||` when every condition must pass. Use `&&` for an all-required rule.
- Forgetting that `!` reverses the truthiness of its operand.
- Writing a long mixture of AND and OR without parentheses.
- Assuming `&&` and `||` always return booleans. They can return one of their operand values.
- Using `||` as a fallback when `0`, `false`, or an empty string is valid. Use `??` when only null or undefined should fall back.
- Comparing a boolean variable with `true` when the variable already says what the condition means.

## Exercises

### Exercise 1 - Entry rules

Create an age number and a boolean for whether a person has a ticket. Use `&&` to print whether both entry requirements are met.

### Exercise 2 - Store hours

Create booleans for whether it is Saturday and whether it is a public holiday. Use `||` to decide whether the store is closed.

### Exercise 3 - Not empty

Create a string variable for a search query. Use `!` to check whether the string is empty, then print an appropriate message.

### Exercise 4 - Three requirements

Create values for whether a user is signed in, has verified their email, and accepted the terms. Use `&&` to decide whether the account setup is complete.

### Exercise 5 - Parenthesize the rule

Create values for whether a user has a pass, is a member, and is old enough. Write a rule where a pass or membership is required, and age is also required. Use parentheses to make the intention clear.

### Exercise 6 - Fallback values

Set a value to `0`, then compare the results of using `value || 10` and `value ?? 10`. Explain why the results differ.

## Coding challenges

### Challenge 1 - Event eligibility

An attendee can join when they are at least 16 and have either a ticket or a guest pass. Create variables for age, ticket status, and guest pass status. Combine the comparisons and boolean values, use parentheses where helpful, and print whether the attendee can join. Test at least four combinations.

### Challenge 2 - Account access

Create variables for whether a user is signed in, whether the account is suspended, and whether the requested page is public. Allow access when the page is public, or when the user is signed in and the account is not suspended. Write the rule with logical operators and parentheses.

### Challenge 3 - Default settings

Create settings for a nickname, a sound preference, and a result limit. Use `??` to provide defaults only for missing values. Confirm that an empty nickname, `false` sound preference, and a limit of `0` remain unchanged.

## Chapter recap

- `&&` is true only when both sides are truthy.
- `||` is true when at least one side is truthy.
- `!` reverses truthiness and returns a boolean.
- Parentheses make combined conditions easier to read.
- `&&` and `||` short-circuit and can return an operand value.
- `??` uses its fallback only for `null` or `undefined`.
- Use explicit comparisons and clear grouping to make rules understandable.

| [Previous: Work with Boolean Values in JavaScript](021-work-with-boolean-values-in-javascript.md) | [Next: Repeat Actions with JavaScript while Loops](023-repeat-actions-with-javascript-while-loops.md) |
| --- | ---: |
## References

- [Logical operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#logical_operators)
