| [Previous: Repeat a Set Number of Times with a for Loop](024-repeat-a-set-number-of-times-with-a-for-loop.md) | [Next: Stop a Loop or Switch with break](026-stop-a-loop-or-switch-with-break.md) |
| --- | ---: |

# 025 - Repeat While a Condition Is True

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 024. You should know loop counters, comparisons, and boolean conditions.  
**Core idea:** A while loop repeats as long as its condition is true, while a do...while loop always runs its body at least once.

## Use while when the stopping point depends on a condition

A while loop checks a condition before each repetition. If the condition is false at the start, the body does not run.

~~~js
let distance = 0;

while (distance < 3) {
    console.log("Distance: " + distance);
    distance++;
}
~~~

The output is Distance: 0, Distance: 1, and Distance: 2. After distance becomes 3, the condition is false and the loop stops.

## Set up a while loop

~~~js
start;

while (condition) {
    // Repeated work
    update;
}
~~~

The start expression prepares the values. The condition determines whether the body should run. The update changes something that can eventually make the condition false.

## The body might run zero times

Because while checks before running the body, an initially false condition skips the loop.

~~~js
let seatsRemaining = 0;

while (seatsRemaining > 0) {
    console.log("Assigning a seat.");
    seatsRemaining--;
}

console.log("No seats were assigned.");
~~~

This is useful when the work should happen only while a requirement is satisfied.

## Use do...while when one run is required

A do...while loop checks its condition after the body. It always performs the body once, even if the condition starts false.

~~~js
let attempt = 1;

do {
    console.log("Attempt " + attempt);
    attempt++;
} while (attempt <= 3);
~~~

The condition comes after the closing brace, and the statement ends with a semicolon.

~~~js
let shouldRepeat = false;

do {
    console.log("This still runs once.");
} while (shouldRepeat);
~~~

## Compare while with for

Use for when the counter and number of repetitions are clear. Use while when the condition is the main idea and the number of repetitions is uncertain.

These loops both count from 1 through 3:

~~~js
for (let count = 1; count <= 3; count++) {
    console.log(count);
}
~~~

~~~js
let count = 1;
while (count <= 3) {
    console.log(count);
    count++;
}
~~~

The while version puts the update in the body, so remember to include it.

## Process values until a condition changes

A while loop is useful when a changing value controls when work finishes:

~~~js
let waterLevel = 5;

while (waterLevel > 0) {
    console.log("Water level: " + waterLevel);
    waterLevel--;
}

console.log("The tank is empty.");
~~~

This example has a known starting level. Real programs might update a condition when an event happens, but the essential rule is the same: the loop needs a way to finish.

## Use a while loop to find a value

~~~js
const values = [4, 9, 12, 18];
let index = 0;

while (index < values.length && values[index] < 10) {
    index++;
}

if (index < values.length) {
    console.log("First value at least 10: " + values[index]);
} else {
    console.log("No value was found.");
}
~~~

The loop advances while the current value is below 10. The length check prevents reading beyond the array.

## Avoid infinite while loops

If the condition never becomes false, the loop will not stop.

~~~js
let pagesRead = 0;

while (pagesRead < 4) {
    console.log("Read a page.");
    pagesRead++;
}
~~~

If pagesRead were never updated, it would remain zero and the condition would stay true forever. Check the update carefully, especially in loops with several branches.

## Common mistakes

- Forgetting to update a value used by the condition.
- Updating in the wrong direction.
- Using while when a simple for loop would make the counter clearer.
- Expecting a while body to run when its first condition is false.
- Forgetting the semicolon after the do...while condition.
- Checking an array value before checking that the index is within the array.
- Changing the condition variable only in one branch when other paths can repeat forever.

## Exercises with solutions

### Exercise 1 - Count by threes

Use a while loop to print 3, 6, 9, and 12.

**Solution**

~~~js
let number = 3;

while (number <= 12) {
    console.log(number);
    number += 3;
}
~~~

### Exercise 2 - Countdown with while

Print 5 through 1, then print Lift off.

**Solution**

~~~js
let seconds = 5;

while (seconds >= 1) {
    console.log(seconds);
    seconds--;
}

console.log("Lift off");
~~~

### Exercise 3 - Run at least once

Use do...while to print a menu once, even when the repeat condition is false.

**Solution**

~~~js
let menuOpen = false;

do {
    console.log("Menu: View, Help, Exit");
} while (menuOpen);
~~~

### Exercise 4 - Sum until a limit

Add the numbers starting at 1 until the total is at least 15. Print the final total.

**Solution**

~~~js
let nextNumber = 1;
let total = 0;

while (total < 15) {
    total += nextNumber;
    nextNumber++;
}

console.log(total); // 15
~~~

## Coding challenges with solutions

### Challenge 1 - Find the first long word

Use a while loop to find the first word with at least six characters in the list. Print it, or print a message if there is no match.

~~~js
const words = ["tree", "river", "mountain", "sky"];
~~~

**Solution**

~~~js
let index = 0;

while (index < words.length && words[index].length < 6) {
    index++;
}

if (index < words.length) {
    console.log(words[index]); // mountain
} else {
    console.log("No long word found.");
}
~~~

### Challenge 2 - Double until the target

Start at 1 and double the value until it reaches or passes 100. Print each value and the final value.

**Solution**

~~~js
let value = 1;

while (value < 100) {
    console.log(value);
    value *= 2;
}

console.log("Reached: " + value); // 128
~~~

### Challenge 3 - Validate a counter

Start with a value of 12. Use a do...while loop to subtract 4 until the value is no longer positive. Print every value, including the final non-positive one.

**Solution**

~~~js
let value = 12;

do {
    console.log(value);
    value -= 4;
} while (value > 0);

console.log(value); // 0
~~~

## Chapter recap

- A while loop checks its condition before running.
- A do...while loop checks after running and therefore runs at least once.
- Update the condition state so the loop eventually ends.
- Check bounds before reading an indexed value.
- Choose for when the counter fits naturally in the loop header.

| [Previous: Repeat a Set Number of Times with a for Loop](024-repeat-a-set-number-of-times-with-a-for-loop.md) | [Next: Stop a Loop or Switch with break](026-stop-a-loop-or-switch-with-break.md) |
| --- | ---: |
## References

- [while statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/while)
