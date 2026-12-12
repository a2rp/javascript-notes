| [Previous: Choose an Alternative with JavaScript else](018-choose-an-alternative-with-javascript-else.md) | [Next: Choose Among Options with JavaScript switch](020-choose-among-options-with-javascript-switch.md) |
| --- | ---: |

# 019 - Choose a Value with the JavaScript Ternary Operator

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 018. You should know comparison operators and `if...else` statements.  
**Core idea:** The conditional operator chooses one of two expressions from a condition and produces a value.

## A compact way to choose between two values

The conditional operator is also called the ternary operator because it uses three parts: a condition, a value for the true case, and a value for the false case.

~~~js
const age = 17;
const accessMessage = age >= 18 ? "Access allowed" : "Ask a guardian";

console.log(accessMessage);
~~~

The condition is checked first. Since `age >= 18` is false, the expression produces `"Ask a guardian"` and stores it in `accessMessage`.

## Read the syntax from left to right

~~~js
condition ? valueWhenTrue : valueWhenFalse
~~~

- The condition must evaluate to a truthy or falsy value.
- `?` separates the condition from the true result.
- The expression before `:` is chosen when the condition is truthy.
- The expression after `:` is chosen when the condition is falsy.

Only one of the two result expressions is evaluated.

## Use it as an expression

An expression produces a value, so a ternary can be assigned, returned later, or used as part of another expression.

~~~js
const isMember = true;
const discountRate = isMember ? 0.15 : 0;

console.log(discountRate);
~~~

The variable receives `0.15` when `isMember` is true and `0` otherwise.

Here is another example that chooses a label:

~~~js
const itemCount = 1;
const itemLabel = itemCount === 1 ? "item" : "items";

console.log(`${itemCount} ${itemLabel}`);
~~~

The output is `1 item`. If `itemCount` were `4`, the output would be `4 items`.

## Compare it with if...else

Both forms can express a two-way choice. Use `if...else` when branches contain multiple statements or need explanation. A ternary can make a small value choice concise.

~~~js
const isOnline = false;
let statusText;

if (isOnline) {
    statusText = "Online";
} else {
    statusText = "Offline";
}
~~~

The same value choice can be written as:

~~~js
const isOnline = false;
const statusText = isOnline ? "Online" : "Offline";
~~~

Pick the version that makes the decision easiest to understand. Do not compress a long block of logic into a hard-to-read line.

## Use a comparison in the condition

~~~js
const cartTotal = 64;
const deliveryMessage = cartTotal >= 50 ? "Delivery is free" : "Delivery fee applies";

console.log(deliveryMessage);
~~~

The conditional operator does not change how comparisons work. The comparison simply decides which result is selected.

## Use a boolean directly

~~~js
const hasAccount = false;
const welcomeMessage = hasAccount ? "Welcome back" : "Create an account to continue";
~~~

When the variable already describes a yes or no state, use it as the condition. Avoid comparing a boolean with `true` or `false` without a reason.

~~~js
// Clear
const isSaving = false;
const buttonText = isSaving ? "Saving..." : "Save";

// Unnecessary comparison
const otherButtonText = isSaving === true ? "Saving..." : "Save";
~~~

## Choose between numbers

~~~js
const temperature = 6;
const layerCount = temperature < 10 ? 2 : 1;

console.log(`Wear ${layerCount} layers.`);
~~~

The true and false results can be numbers, strings, booleans, or other expressions, as long as the chosen result makes sense for the variable.

## Know which condition is tested

The condition uses JavaScript truthiness. A boolean is clearest for a beginner, but other values can also be tested.

~~~js
const userName = "Asha";
const greeting = userName ? `Hello, ${userName}` : "Hello, guest";
~~~

An empty string is falsy, while a non-empty string is truthy. For numeric checks such as a minimum score, prefer an explicit comparison like `score >= 60` so the rule is clear.

## Avoid nested ternaries

It is possible to place one ternary inside another, but the result quickly becomes difficult to scan.

~~~js
const score = 81;
const grade = score >= 90 ? "A" : score >= 75 ? "B" : score >= 60 ? "C" : "Practice";
~~~

For several choices, use an `if...else if...else` chain instead:

~~~js
let grade;

if (score >= 90) {
    grade = "A";
} else if (score >= 75) {
    grade = "B";
} else if (score >= 60) {
    grade = "C";
} else {
    grade = "Practice";
}
~~~

The longer form makes each range and result easier to match.

## Common mistakes

- Using `:` where `?` belongs, or leaving out one of the two result expressions.
- Confusing `?` with optional punctuation. Both the `?` and `:` are required parts of the operator.
- Expecting the operator to run multiple statements. It chooses between expressions that produce values.
- Using a ternary for a complicated decision that would be clearer with `if...else`.
- Nesting ternaries until the order of choices is hard to follow.
- Forgetting that the condition can use a comparison, a boolean, or another expression that evaluates to truthy or falsy.

## Exercises

### Exercise 1 - Age label

Create an `age` variable and use a ternary to choose `Adult` when the age is at least `18`, otherwise choose `Minor`. Print the result.

### Exercise 2 - Login button

Use a boolean called `isLoggedIn`. Choose `Log out` when it is true and `Log in` when it is false.

### Exercise 3 - Even or odd

Use a number and the remainder operator `%` to choose the text `Even` or `Odd` with one ternary expression.

### Exercise 4 - Stock message

Use a `stockCount` number to choose `In stock` when the value is greater than `0`, and `Out of stock` otherwise.

### Exercise 5 - Singular or plural

Use an `alertCount` value to choose the word `alert` for exactly one and `alerts` for every other value. Print the number and chosen word together.

### Exercise 6 - Free delivery

Use a cart total to choose a delivery fee. Orders of at least `75` receive a fee of `0`; other orders receive a fee of `8`. Print the selected fee.

## Coding challenges

### Challenge 1 - Profile summary

Create variables for a user's name, online state, and premium membership. Use ternary expressions to choose an online status label and a membership label, then print a short profile summary. Test both true and false values.

### Challenge 2 - Score feedback

Use a score and a ternary expression to choose between `Passed` for a score of at least `60` and `Try again` otherwise. Then rewrite the same decision with `if...else` and compare which version is easier to read for this case.

### Challenge 3 - Checkout label

Use an item count and a cart total to produce a message with the correct singular or plural word and a free-delivery notice when the cart total is at least `75`. Keep the decisions readable. Use separate variables for intermediate labels if the full message becomes crowded.

## Chapter recap

- The ternary operator is the only JavaScript operator with three operands.
- Its shape is `condition ? valueWhenTrue : valueWhenFalse`.
- It evaluates the condition and produces one of two values.
- Use it for a concise, simple two-way value choice.
- Use `if...else` for multiple statements or complex decisions.
- Avoid nested ternaries when an `if...else if` chain is clearer.

| [Previous: Choose an Alternative with JavaScript else](018-choose-an-alternative-with-javascript-else.md) | [Next: Choose Among Options with JavaScript switch](020-choose-among-options-with-javascript-switch.md) |
| --- | ---: |
## References

- [Conditional (ternary) operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_operator)
