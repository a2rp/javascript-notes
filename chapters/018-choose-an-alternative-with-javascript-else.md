| [Previous: Run Code When a Condition Is True with if](017-run-code-when-a-condition-is-true-with-if.md) | [Next: Choose a Value with the JavaScript Ternary Operator](019-choose-a-value-with-the-ternary-operator.md) |
| --- | ---: |

# 018 - Choose an Alternative with JavaScript else

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 017. You should know booleans, comparisons, and `if` statements.  
**Core idea:** Use `else` to run one path when an `if` condition is false, and use `else if` to check additional conditions.

## Give a decision two possible paths

An `if` statement handles the case where a condition is true. Add `else` when the program also needs to respond when that condition is false.

~~~js
const temperature = 12;

if (temperature >= 20) {
    console.log("It is warm outside.");
} else {
    console.log("It is cool outside.");
}
~~~

The condition is false, so JavaScript runs the `else` block. Exactly one of these two blocks runs.

## Write the if...else shape

~~~js
if (condition) {
    // Runs when condition is true
} else {
    // Runs when condition is false
}
~~~

Keep `else` directly after the closing brace of the `if` block. It does not have a condition of its own. The condition belongs to `if`.

## Make a yes or no choice

~~~js
const hasTicket = true;

if (hasTicket) {
    console.log("You may enter.");
} else {
    console.log("Please get a ticket first.");
}
~~~

Boolean variables can make conditions easy to read. Here, `hasTicket` is true, so the first message appears.

## Choose based on a comparison

~~~js
const points = 42;

if (points >= 50) {
    console.log("Target reached.");
} else {
    console.log("Keep going.");
}
~~~

The comparison produces a boolean value. A score of `42` is below `50`, so the alternative message runs.

## Check more than two outcomes with else if

Use `else if` when there are several possible conditions. JavaScript checks them from top to bottom and runs the first matching block. If none match, the final `else` runs.

~~~js
const score = 82;

if (score >= 90) {
    console.log("Grade: A");
} else if (score >= 75) {
    console.log("Grade: B");
} else if (score >= 60) {
    console.log("Grade: C");
} else {
    console.log("More practice is needed.");
}
~~~

The score is `82`. The first condition is false, and the second is true, so JavaScript prints `Grade: B` and skips the remaining branches.

## Put conditions in a useful order

With ranges, test the more specific or higher boundary first. If the broad condition comes first, later branches may never run.

~~~js
const score = 95;

if (score >= 60) {
    console.log("Passed");
} else if (score >= 90) {
    console.log("Excellent result");
}
~~~

This order is a mistake. A score of `95` already matches `score >= 60`, so the excellent-result branch is unreachable. Reorder the checks:

~~~js
if (score >= 90) {
    console.log("Excellent result");
} else if (score >= 60) {
    console.log("Passed");
} else {
    console.log("Try again");
}
~~~

## Use else if for named categories

~~~js
const deliveryStatus = "packing";

if (deliveryStatus === "received") {
    console.log("Your order is complete.");
} else if (deliveryStatus === "packing") {
    console.log("Your order is being prepared.");
} else if (deliveryStatus === "shipping") {
    console.log("Your order is on its way.");
} else {
    console.log("We could not find that status.");
}
~~~

The final `else` is a useful fallback for values the program does not expect.

## Store the result of a decision

When a value must be assigned in different branches, declare it with `let` before the conditional. Each branch can then give it a value.

~~~js
const isMember = false;
let shippingCost;

if (isMember) {
    shippingCost = 0;
} else {
    shippingCost = 6;
}

console.log(shippingCost);
~~~

The variable starts without a value, but both branches assign it before it is used. You can also keep the choice inside each branch if that makes the code easier to follow.

## Combine conditions when they describe one rule

Use `else if` for alternatives. Use logical operators such as `&&` or `||` when a single outcome depends on multiple parts of one rule.

~~~js
const age = 22;
const hasInvitation = true;

if (age >= 18 && hasInvitation) {
    console.log("Entry approved.");
} else {
    console.log("Entry not approved.");
}
~~~

Both conditions must be true because they are joined with `&&`.

## Use a conditional expression for a small value choice

For a short choice that produces a value, the conditional operator can be compact. The `if...else` form is often easier for beginners to read, especially when each branch has multiple statements.

~~~js
const isOpen = false;
const message = isOpen ? "Open now" : "Closed now";

console.log(message);
~~~

This operator is introduced here as another way to express two alternatives. Its full syntax is `condition ? valueWhenTrue : valueWhenFalse`.

## Common mistakes

- Writing a condition after `else`. Use `else if (condition)` when another check is needed.
- Forgetting braces around a branch. Braces make the branch boundaries clear and help prevent accidental logic errors.
- Putting a broad condition before a narrower one in an `else if` chain.
- Expecting every matching branch to run. An `if...else if...else` chain runs only the first matching branch.
- Using `=` to compare values. Use `===` for equality checks.
- Reading a variable before any branch assigns it a useful value.

## Exercises

### Exercise 1 - Positive or not

Create a `temperature` variable. Print `Above freezing` when it is greater than `0`; otherwise print `Freezing or below`.

### Exercise 2 - Even or odd

Create a number. Use the remainder operator `%` and an `if...else` statement to print whether it is even or odd.

### Exercise 3 - Password length

Store a password string. Print `Password accepted` when its `.length` is at least `8`, and `Use at least 8 characters` otherwise.

### Exercise 4 - Shipping cost

Store an order total. Set shipping to `0` for totals of at least `50`, or `5` otherwise. Print the selected shipping cost.

### Exercise 5 - Weather message

Use a numeric temperature and an `if...else if...else` chain to print one of three messages: `Cold`, `Mild`, or `Hot`. Choose sensible boundaries and test values at each boundary.

### Exercise 6 - Day label

Store a day number from `1` to `7`. Use an `else if` chain to print the matching day name, and show an error message for any other number.

## Coding challenges

### Challenge 1 - Score bands

Write a score classifier for values from `0` to `100`. Print `Invalid score` for values outside that range. Otherwise print `Excellent` for `90` and above, `Strong` for `75` to `89`, `Developing` for `60` to `74`, and `Keep practicing` below `60`. Test the boundary values `-1`, `0`, `59`, `60`, `74`, `75`, `89`, `90`, `100`, and `101`.

### Challenge 2 - Simple checkout decision

Use variables for an item's price, a membership flag, and a coupon flag. Apply a membership discount only when the person is a member, then apply a coupon discount only when the coupon is available. Print the final total and a message explaining whether a discount was applied. Decide which checks should be separate and which belong in one condition.

### Challenge 3 - Delivery estimate

Use an order value and a delivery region. Give free delivery only when the order meets your chosen minimum and the region is local. Give a different fee for non-local delivery, and a standard fee otherwise. Include a clear fallback for an unknown region and test all branches.

## Chapter recap

- `else` handles the false path of an `if` condition.
- `else if` checks additional conditions in order.
- An `if...else if...else` chain runs one matching branch at most.
- Put range checks in an order that lets every intended branch be reached.
- Give variables a value in every path before using them.
- Use logical operators when one rule depends on multiple conditions.

| [Previous: Run Code When a Condition Is True with if](017-run-code-when-a-condition-is-true-with-if.md) | [Next: Choose a Value with the JavaScript Ternary Operator](019-choose-a-value-with-the-ternary-operator.md) |
| --- | ---: |
## References

- [if...else statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else)
