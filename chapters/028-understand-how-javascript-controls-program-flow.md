| [Previous: Skip an Iteration with continue](027-skip-an-iteration-with-continue.md) | [Next: Store and Combine Text with JavaScript Strings](029-store-and-combine-text-with-javascript-strings.md) |
| --- | ---: |

# 028 - Understand How JavaScript Controls Program Flow

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 027. You should know conditions, loops, break, and continue.  
**Core idea:** Program flow is the order JavaScript follows when it executes statements. Conditions, loops, and jump statements can change that order.

## Start with normal sequential flow

By default, JavaScript runs statements in order from top to bottom.

~~~js
const first = 5;
const second = 7;
const total = first + second;

console.log(total); // 12
~~~

JavaScript creates first, creates second, calculates total, and then prints it. Each statement can use values created earlier.

## Choose a path with a condition

An if statement selects code based on a condition.

~~~js
const balance = 35;
let message;

if (balance >= 50) {
    message = "You qualify for free delivery.";
} else {
    message = "A delivery fee applies.";
}

console.log(message);
~~~

Only one branch runs. Conditions let a program choose which statements to execute.

## Select among exact values

A switch statement chooses a matching case for one expression.

~~~js
const view = "settings";

switch (view) {
    case "home":
        console.log("Show the home view.");
        break;
    case "settings":
        console.log("Show settings.");
        break;
    default:
        console.log("Show the fallback view.");
}
~~~

The break statement prevents execution from falling into the next case.

## Repeat work with a loop

Loops move control back to an earlier part of the program while a condition allows it.

~~~js
for (let page = 1; page <= 3; page++) {
    console.log("Loading page " + page);
}
~~~

The loop body runs three times. Each update moves the program toward the condition becoming false.

## Change flow with jump statements

- break exits the nearest loop or switch.
- continue skips the rest of the current loop iteration.
- return exits a function and can provide a value. Functions are covered later.
- throw signals an error. Error handling is covered in a later topic.

~~~js
for (let number = 1; number <= 5; number++) {
    if (number === 2) {
        continue;
    }

    if (number === 5) {
        break;
    }

    console.log(number);
}
~~~

The loop skips 2, prints 1, 3, and 4, then ends before printing 5.

## Trace a program in order

Tracing means following a program one statement at a time and keeping track of its values.

~~~js
let points = 2;
points += 3;

if (points >= 5) {
    points++;
}

console.log(points);
~~~

First points is 2. Then it becomes 5. The condition is true, so it becomes 6. The output is 6.

## Use a state variable to control repetition

A state variable records information that can affect what happens next.

~~~js
let isPlaying = true;
let turn = 1;

while (isPlaying && turn <= 3) {
    console.log("Turn " + turn);
    turn++;
}

isPlaying = false;
~~~

The loop continues while both conditions are true. Changing a state value can alter a later decision.

## Keep control flow readable

Long conditions and deeply nested blocks are hard to trace. Use clear variable names, braces, and small sections.

~~~js
const hasTicket = true;
const isOldEnough = true;
const canEnter = hasTicket && isOldEnough;

if (canEnter) {
    console.log("Entry approved.");
} else {
    console.log("Entry requirements are not met.");
}
~~~

The named canEnter value makes the combined rule easier to understand.

## Common mistakes

- Assuming statements run in a different order than they appear.
- Forgetting that a condition controls whether a branch runs.
- Forgetting to update a loop condition value.
- Confusing continue, which skips one iteration, with break, which exits a loop.
- Leaving out break in a switch and causing fall-through.
- Changing a state value before a condition that needs its old value.
- Trying to trace a complex program all at once instead of following one statement at a time.

## Exercises with solutions

### Exercise 1 - Trace sequential statements

Predict the output, then explain the order.

~~~js
let value = 4;
value *= 2;
value -= 3;
console.log(value);
~~~

**Solution**

~~~js
let value = 4;
value *= 2; // 8
value -= 3; // 5
console.log(value); // 5
~~~

### Exercise 2 - Trace a condition

Predict which message appears.

~~~js
const stock = 0;
if (stock > 0) {
    console.log("Available");
} else {
    console.log("Sold out");
}
~~~

**Solution**

The comparison is false, so the output is Sold out.

### Exercise 3 - Trace continue

List the numbers printed.

~~~js
for (let number = 1; number <= 4; number++) {
    if (number === 2) {
        continue;
    }
    console.log(number);
}
~~~

**Solution**

The output is 1, 3, and 4. The iteration for 2 is skipped.

### Exercise 4 - Trace break

List the numbers printed.

~~~js
for (let number = 1; number <= 4; number++) {
    if (number === 3) {
        break;
    }
    console.log(number);
}
~~~

**Solution**

The output is 1 and 2. The loop exits when number becomes 3.

## Coding challenges with solutions

### Challenge 1 - Order tracker

Use a status string and conditional statements to print a different message for new, packed, and shipped orders. Print a fallback for other values.

**Solution**

~~~js
const status = "packed";

if (status === "new") {
    console.log("Order received.");
} else if (status === "packed") {
    console.log("Order is ready to ship.");
} else if (status === "shipped") {
    console.log("Order is on its way.");
} else {
    console.log("Unknown order status.");
}
~~~

### Challenge 2 - Find a number and stop

Search an array for the first value greater than 10. Stop at the first match and print its index.

**Solution**

~~~js
const values = [3, 8, 12, 14];
let foundIndex = -1;

for (let index = 0; index < values.length; index++) {
    if (values[index] > 10) {
        foundIndex = index;
        break;
    }
}

console.log(foundIndex); // 2
~~~

### Challenge 3 - Print only eligible scores

Print scores of at least 60. Skip the others and stop after the first score of 100.

**Solution**

~~~js
const scores = [45, 60, 82, 100, 73];

for (let index = 0; index < scores.length; index++) {
    if (scores[index] < 60) {
        continue;
    }
    if (scores[index] === 100) {
        break;
    }
    console.log(scores[index]);
}
~~~

The output is 60 and 82. The score 45 is skipped, and the loop stops when it reaches 100.

## Chapter recap

- JavaScript normally executes statements in order.
- Conditions choose branches.
- Loops repeat a block while a condition allows.
- break exits a loop or switch, while continue skips one loop iteration.
- Trace one statement at a time to understand a program's flow.
- Clear names and small blocks make decisions easier to follow.

| [Previous: Skip an Iteration with continue](027-skip-an-iteration-with-continue.md) | [Next: Store and Combine Text with JavaScript Strings](029-store-and-combine-text-with-javascript-strings.md) |
| --- | ---: |
## References

- [Control flow and error handling](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling)
