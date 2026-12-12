# Chapter 083 - Control Repeated Work with JavaScript Loops

| Previous | Next |
| --- | --- |
| [Review JavaScript Map Tools](082-review-javascript-map-tools.md) | [Loop Through JavaScript Iterables](084-loop-through-javascript-iterables.md) |

Loops repeat a block of code while a condition is true or while items remain. Choose a loop based on whether you know the number of repeats, need to check before each repeat, or want to process a collection.

## for loop

Use for when initialization, condition, and update fit together:

~~~js
for (let step = 1; step <= 3; step += 1) {
    console.log("Step " + step);
}
~~~

The loop runs initialization once, checks the condition before each pass, runs the body, then performs the update.

## while loop

Use while when repetition depends on a condition:

~~~js
let energy = 3;

while (energy > 0) {
    console.log("Keep going");
    energy -= 1;
}
~~~

Change a value used by the condition so the loop can eventually stop.

## do...while loop

The body runs at least once because the condition is checked afterwards:

~~~js
let attempts = 0;

do {
    attempts += 1;
} while (attempts < 3);

console.log(attempts); // 3
~~~

## break and continue

break exits the nearest loop. continue skips to the next iteration:

~~~js
for (let number = 1; number <= 5; number += 1) {
    if (number === 2) {
        continue;
    }
    if (number === 4) {
        break;
    }
    console.log(number); // 1, then 3
}
~~~

## Nested loops

~~~js
for (let row = 1; row <= 2; row += 1) {
    for (let column = 1; column <= 3; column += 1) {
        console.log(row + "," + column);
    }
}
~~~

Each pass of the outer loop runs the inner loop from start to finish. Labelled break can exit a specific outer loop, but simpler control flow is usually easier to read.

## Avoid infinite loops

A loop can run forever if its condition never becomes false:

~~~js
let count = 0;
while (count < 3) {
    count += 1;
}
console.log(count); // 3
~~~

## Exercises with solutions

### Exercise 1

Print 1 through 4 using a for loop.

~~~js
for (let n = 1; n <= 4; n += 1) {
    console.log(n);
}
~~~

### Exercise 2

Use while to count down from 3 to 1.

~~~js
let remaining = 3;
while (remaining > 0) {
    console.log(remaining);
    remaining -= 1;
}
~~~

### Exercise 3

Skip 3 while printing 1 through 5.

~~~js
for (let n = 1; n <= 5; n += 1) {
    if (n === 3) continue;
    console.log(n); // 1, 2, 4, 5
}
~~~

## Coding challenge - Find the first multiple

Search from 1 through 20 and stop at the first number divisible by both 4 and 6:

~~~js
let answer = 0;
for (let n = 1; n <= 20; n += 1) {
    if (n % 4 === 0 && n % 6 === 0) {
        answer = n;
        break;
    }
}
console.log(answer); // 12
~~~

## Key takeaways

- for is useful when the repeat count or counter is clear.
- while checks before each pass; do...while runs at least once.
- break exits a loop and continue skips the current pass.
- Ensure the loop's condition eventually becomes false.

| Previous | Next |
| --- | --- |
| [Review JavaScript Map Tools](082-review-javascript-map-tools.md) | [Loop Through JavaScript Iterables](084-loop-through-javascript-iterables.md) |
## References

- [Loops and iteration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)
