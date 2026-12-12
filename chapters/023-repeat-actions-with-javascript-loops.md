| [Previous: Combine Conditions with JavaScript Logical Operators](022-combine-conditions-with-javascript-logical-operators.md) | [Next: Repeat a Set Number of Times with a for Loop](024-repeat-a-set-number-of-times-with-a-for-loop.md) |
| --- | ---: |

# 023 - Repeat Actions with JavaScript Loops

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 022. You should know variables, comparisons, booleans, and conditions.  
**Core idea:** A loop repeats a block of code so you do not have to write the same instruction again and again.

## Why programs use loops

If a page needs to print one message several times, a loop describes that repetition once instead of copying the same statement.

~~~js
let count = 1;

while (count <= 5) {
    console.log("Keep practicing.");
    count++;
}
~~~

The message appears five times. The loop checks a condition, runs its body while the condition is true, and changes count so the condition eventually becomes false.

## The parts of a repeating loop

Many loops have three ideas:

1. A starting value that tracks progress.
2. A condition that decides whether another repetition should run.
3. An update that moves toward the condition becoming false.

~~~js
let step = 1;         // Start
while (step <= 3) {   // Continue while this is true
    console.log(step);
    step++;           // Update
}
~~~

The output is 1, 2, and 3. After the third repetition, step becomes 4, so the condition is false and the loop ends.

## Choose a loop for the task

- Use a for loop when you know how many repetitions you need or are counting through a range.
- Use a while loop when repetition depends on a condition and the number of repetitions is not known in advance.
- Use a do...while loop when the body must run at least once before checking the condition.

These loops can often solve the same problem. Choose the form that makes the start, stop, and update easiest to understand.

## Repeat a known number of times

A for loop keeps the starting value, condition, and update together:

~~~js
for (let attempt = 1; attempt <= 3; attempt++) {
    console.log("Attempt " + attempt);
}
~~~

The output is Attempt 1, Attempt 2, and Attempt 3. The for loop syntax is covered in detail in the next chapter.

## Repeat while a condition is true

A while loop checks its condition before each repetition:

~~~js
let battery = 3;
while (battery > 0) {
    console.log("Battery level: " + battery);
    battery--;
}
console.log("Recharge the device.");
~~~

The message inside the loop prints while the battery is above zero. When it reaches zero, the loop ends and the final message runs.

## Run once before checking

A do...while loop runs its body first and checks its condition afterward:

~~~js
let passNumber = 1;
do {
    console.log("Showing instructions, pass " + passNumber);
    passNumber++;
} while (passNumber <= 2);
~~~

The do...while form is useful when the body should happen at least once. Its condition must end with a semicolon. Even a false condition does not skip the first run:

~~~js
let isReady = false;
do {
    console.log("This prints once.");
} while (isReady);
~~~

## Stop an infinite loop

A loop must make progress toward ending. If its condition remains true forever, it does not stop.

~~~js
let number = 1;
while (number <= 3) {
    console.log(number);
    number++; // Without an update, number stays at 1 forever
}
~~~

Before running a loop, check that every path either changes the condition or exits the loop. Accidental infinite loops can make a tab unresponsive.

## Count up and count down

An update can increase or decrease a value:

~~~js
for (let floor = 1; floor <= 4; floor++) {
    console.log("Going up to floor " + floor);
}
for (let seconds = 3; seconds > 0; seconds--) {
    console.log(seconds);
}
console.log("Go!");
~~~

The first loop counts upward. The second counts down and stops when seconds reaches zero.

## Use a loop to build a total

A variable declared outside the loop can hold a result that grows on each repetition:

~~~js
let total = 0;
for (let value = 1; value <= 4; value++) {
    total += value;
}
console.log(total); // 10
~~~

Each pass adds the current value. The calculation is 1 + 2 + 3 + 4.

## Use loops to inspect a sequence

This example prints each character in a short word using its position:

~~~js
const word = "code";
for (let index = 0; index < word.length; index++) {
    console.log(word[index]);
}
~~~

The positions begin at zero, so the loop continues while index is less than the number of characters.

## Understand nested loops

A loop can run inside another loop. For every outer repetition, the inner loop completes its repetitions:

~~~js
for (let row = 1; row <= 2; row++) {
    for (let seat = 1; seat <= 3; seat++) {
        console.log("Row " + row + ", seat " + seat);
    }
}
~~~

This prints six row and seat combinations. Start with small limits when learning nested loops so the output stays easy to inspect.

## Common loop mistakes

- Forgetting to update the value used by the condition.
- Using a less-than check when the final value should be included, or an inclusive check when it should not.
- Changing the counter in the wrong direction.
- Starting from zero but counting as if the first position were one.
- Writing a loop condition that is always true.
- Putting a total variable inside the loop when the total must survive between repetitions.
- Choosing a nested loop when one loop is enough.

## Exercises with solutions

### Exercise 1 - Print three reminders

Use a loop to print Review your notes three times.

**Solution**

~~~js
for (let reminder = 1; reminder <= 3; reminder++) {
    console.log("Review your notes");
}
~~~

### Exercise 2 - Count from 4 to 8

Print every whole number from 4 through 8.

**Solution**

~~~js
for (let number = 4; number <= 8; number++) {
    console.log(number);
}
~~~

### Exercise 3 - Countdown

Print 3, 2, and 1, then print Start.

**Solution**

~~~js
for (let count = 3; count >= 1; count--) {
    console.log(count);
}
console.log("Start");
~~~

### Exercise 4 - Add the first five numbers

Use a loop to calculate the sum of 1 through 5.

**Solution**

~~~js
let sum = 0;
for (let number = 1; number <= 5; number++) {
    sum += number;
}
console.log(sum); // 15
~~~

## Coding challenges with solutions

### Challenge 1 - Multiplication table

Print the multiples of 7 from 7 through 70.

**Solution**

~~~js
for (let multiplier = 1; multiplier <= 10; multiplier++) {
    console.log("7 x " + multiplier + " = " + 7 * multiplier);
}
~~~

### Challenge 2 - Score total and average

Given the scores 8, 6, 10, and 9, use a loop to calculate their total and average.

**Solution**

~~~js
const scores = [8, 6, 10, 9];
let totalScore = 0;
for (let index = 0; index < scores.length; index++) {
    totalScore += scores[index];
}
const average = totalScore / scores.length;
console.log(totalScore); // 33
console.log(average);    // 8.25
~~~

### Challenge 3 - Small pattern

Use nested loops to print three rows, each containing four asterisk characters.

**Solution**

~~~js
for (let row = 1; row <= 3; row++) {
    let pattern = "";
    for (let column = 1; column <= 4; column++) {
        pattern += "*";
    }
    console.log(pattern);
}
~~~

## Chapter recap

- Loops repeat code while a condition allows more work.
- A loop needs a clear start, condition, and progress update.
- Use for for a known count, while for a condition-led repetition, and do...while when the body must run once.
- Make sure the loop can end.
- Keep totals or collected results outside the loop when they need to persist.
- Nested loops repeat the inner loop for each outer iteration.

| [Previous: Combine Conditions with JavaScript Logical Operators](022-combine-conditions-with-javascript-logical-operators.md) | [Next: Repeat a Set Number of Times with a for Loop](024-repeat-a-set-number-of-times-with-a-for-loop.md) |
| --- | ---: |
## References

- [Loops and iteration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)
