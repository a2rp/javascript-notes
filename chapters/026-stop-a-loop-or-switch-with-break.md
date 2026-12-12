| [Previous: Repeat While a Condition Is True](025-repeat-while-a-condition-is-true.md) | [Next: Skip an Iteration with continue](027-skip-an-iteration-with-continue.md) |
| --- | ---: |

# 026 - Stop a Loop or Switch with break

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 025. You should know loops, conditions, and switch statements.  
**Core idea:** The break statement exits the nearest loop or switch immediately and continues with the statement after it.

## Stop a loop when a condition is met

A loop normally ends when its condition becomes false. Use break when the program should stop earlier.

~~~js
for (let number = 1; number <= 8; number++) {
    if (number === 5) {
        break;
    }

    console.log(number);
}

console.log("Loop finished.");
~~~

The loop prints 1, 2, 3, and 4. When number becomes 5, break exits the loop. The update expression does not run after that break, and the next statement after the loop runs.

## Search a list and stop at the first match

When the first match is enough, break avoids unnecessary work.

~~~js
const members = ["Kiran", "Maya", "Omar", "Ravi"];
let matchIndex = -1;

for (let index = 0; index < members.length; index++) {
    if (members[index] === "Omar") {
        matchIndex = index;
        break;
    }
}

console.log(matchIndex); // 2
~~~

The loop stops after finding Omar. The value -1 indicates that no match was found if the loop reaches its end.

## Exit a while loop

The break statement works with while loops too.

~~~js
let attempts = 0;

while (attempts < 5) {
    attempts++;

    if (attempts === 3) {
        console.log("Stopping after three attempts.");
        break;
    }

    console.log("Attempt " + attempts);
}
~~~

The message for attempt 3 does not print because the break runs before it.

## Use break in a switch statement

In a switch, break exits the switch after a matching case. Without it, execution continues into the following case.

~~~js
const action = "save";

switch (action) {
    case "open":
        console.log("Opening.");
        break;
    case "save":
        console.log("Saving.");
        break;
    default:
        console.log("Unknown action.");
}
~~~

The save case prints its message and break prevents the default block from running.

## Understand which loop break exits

In nested loops, an unlabelled break exits only the nearest enclosing loop.

~~~js
for (let row = 1; row <= 3; row++) {
    for (let seat = 1; seat <= 4; seat++) {
        if (seat === 3) {
            break;
        }
        console.log("Row " + row + ", seat " + seat);
    }
}
~~~

For every row, the inner loop stops when seat reaches 3. The outer loop continues to the next row.

## Exit an outer loop with a label

A label can name a loop, and break followed by that label exits the named loop. This is less common, so use it only when it makes nested control flow clearer.

~~~js
let foundRow = -1;
let foundColumn = -1;

searchGrid: for (let row = 0; row < 3; row++) {
    for (let column = 0; column < 3; column++) {
        if (row === 1 && column === 2) {
            foundRow = row;
            foundColumn = column;
            break searchGrid;
        }
    }
}

console.log(foundRow, foundColumn); // 1 2
~~~

The labeled break exits the outer loop too. For many tasks, putting the search in a function and returning from it is easier to maintain, but functions are covered later.

## break and continue do different jobs

Break stops the entire loop. Continue skips the rest of the current iteration and moves to the next one.

~~~js
for (let number = 1; number <= 5; number++) {
    if (number === 3) {
        break;
    }
    console.log(number);
}
~~~

This prints 1 and 2, then stops. The next chapter explains continue.

## Common mistakes

- Placing break outside a loop or switch. JavaScript only allows an unlabelled break in those structures.
- Forgetting that break exits the nearest loop, not every enclosing loop.
- Putting break before a needed assignment or output statement.
- Using break when the loop condition can express the stopping rule more clearly.
- Forgetting break in a switch and accidentally falling through.
- Adding labels to simple loops where an ordinary break is clearer.

## Exercises with solutions

### Exercise 1 - Stop at four

Count from 1 upward, but stop before printing 4.

**Solution**

~~~js
for (let count = 1; count <= 8; count++) {
    if (count === 4) {
        break;
    }
    console.log(count);
}
~~~

### Exercise 2 - Find a color

Search the list for violet. Store its position and stop after finding it.

~~~js
const colors = ["blue", "green", "violet", "amber"];
~~~

**Solution**

~~~js
let position = -1;

for (let index = 0; index < colors.length; index++) {
    if (colors[index] === "violet") {
        position = index;
        break;
    }
}

console.log(position); // 2
~~~

### Exercise 3 - Switch action

Write a switch for the action remove. Print Removed and make sure the default case does not run.

**Solution**

~~~js
const action = "remove";

switch (action) {
    case "remove":
        console.log("Removed");
        break;
    default:
        console.log("No action matched");
}
~~~

### Exercise 4 - Nested loop behavior

In a two-row loop with three columns, stop the inner loop when the column reaches 2. Predict how many messages print, then write the code.

**Solution**

~~~js
for (let row = 1; row <= 2; row++) {
    for (let column = 1; column <= 3; column++) {
        if (column === 2) {
            break;
        }
        console.log(row, column);
    }
}
~~~

Two messages print, one for each row, because break only exits the inner loop.

## Coding challenges with solutions

### Challenge 1 - First number over a limit

Find the first number greater than 20 in the list and stop searching once it is found.

~~~js
const readings = [12, 18, 24, 31, 17];
~~~

**Solution**

~~~js
let firstAboveLimit;

for (let index = 0; index < readings.length; index++) {
    if (readings[index] > 20) {
        firstAboveLimit = readings[index];
        break;
    }
}

console.log(firstAboveLimit); // 24
~~~

### Challenge 2 - Validate a menu choice

Use a switch to handle help, restart, and exit. Print one response for the selected choice and stop each matching case correctly.

**Solution**

~~~js
const choice = "restart";

switch (choice) {
    case "help":
        console.log("Showing help.");
        break;
    case "restart":
        console.log("Restarting.");
        break;
    case "exit":
        console.log("Closing.");
        break;
    default:
        console.log("Choose help, restart, or exit.");
}
~~~

### Challenge 3 - Search a grid

Search a three by three grid for the target value 7. Record its row and column, then exit both loops when it is found.

**Solution**

~~~js
const grid = [
    [2, 4, 6],
    [1, 7, 9],
    [3, 5, 8]
];

let targetRow = -1;
let targetColumn = -1;

findTarget: for (let row = 0; row < grid.length; row++) {
    for (let column = 0; column < grid[row].length; column++) {
        if (grid[row][column] === 7) {
            targetRow = row;
            targetColumn = column;
            break findTarget;
        }
    }
}

console.log(targetRow, targetColumn); // 1 1
~~~

## Chapter recap

- break exits a loop or switch immediately.
- Statements after the loop or switch continue normally.
- In nested loops, an ordinary break exits only the nearest loop.
- A labeled break can exit a specifically named outer loop.
- In a switch, break prevents unwanted fall-through.
- Use break when the program has enough information to stop early.

| [Previous: Repeat While a Condition Is True](025-repeat-while-a-condition-is-true.md) | [Next: Skip an Iteration with continue](027-skip-an-iteration-with-continue.md) |
| --- | ---: |
## References

- [break statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/break)
