| [Previous: Repeat Actions with JavaScript Loops](023-repeat-actions-with-javascript-loops.md) | [Next: Repeat While a Condition Is True](025-repeat-while-a-condition-is-true.md) |
| --- | ---: |

# 024 - Repeat a Set Number of Times with a for Loop

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 023. You should understand loop conditions and counters.  
**Core idea:** A for loop places its starting expression, continuation condition, and update in one compact header.

## Write a basic for loop

Use a for loop when the repetition follows a counter or a known range.

~~~js
for (let round = 1; round <= 4; round++) {
    console.log("Round " + round);
}
~~~

This prints Round 1 through Round 4. The loop stops after the condition becomes false.

## Read the three expressions

~~~js
for (start; condition; update) {
    // Repeated work
}
~~~

1. The start expression runs once before the loop begins.
2. The condition is checked before each repetition. If it is false, the loop ends.
3. The update runs after each repetition, then JavaScript checks the condition again.

Here is the order for the first two rounds:

~~~js
for (let number = 1; number <= 2; number++) {
    console.log(number);
}
~~~

JavaScript starts at 1, checks the condition, prints 1, updates to 2, checks again, prints 2, updates to 3, then stops because 3 is not less than or equal to 2.

## Count from zero

Counters often start at zero, especially when they represent positions in text or arrays.

~~~js
for (let index = 0; index < 4; index++) {
    console.log(index);
}
~~~

This prints 0, 1, 2, and 3. The condition uses less than because the last desired value is 3.

## Count through array positions

The first array item has index zero. Compare the counter with the array length so every valid position is visited.

~~~js
const colors = ["teal", "coral", "violet"];

for (let index = 0; index < colors.length; index++) {
    console.log(index + ": " + colors[index]);
}
~~~

The output pairs each index with its color. The condition is index less than length, not index less than or equal to length. An index equal to length is outside the array.

## Count backward

Change the starting value, condition, and update to move in reverse.

~~~js
for (let number = 5; number >= 1; number--) {
    console.log(number);
}
~~~

This prints 5, 4, 3, 2, and 1. A backward loop must use a condition and update that move toward each other.

## Change by a step size

The update expression can add more than one each time:

~~~js
for (let evenNumber = 2; evenNumber <= 12; evenNumber += 2) {
    console.log(evenNumber);
}
~~~

This prints the even numbers from 2 through 12.

A loop can also count down by two:

~~~js
for (let number = 9; number >= 1; number -= 2) {
    console.log(number);
}
~~~

## Calculate a total

Keep the running total outside the loop so it is available after the loop ends.

~~~js
const prices = [4, 7, 3];
let total = 0;

for (let index = 0; index < prices.length; index++) {
    total += prices[index];
}

console.log(total); // 14
~~~

The total starts at zero and receives each price in turn.

## Leave an expression out when needed

The three expressions in a for loop are optional. If the counter is set before the loop, the start expression can be empty:

~~~js
let page = 2;

for (; page <= 4; page++) {
    console.log(page);
}
~~~

If the update happens inside the body, the third expression can be empty:

~~~js
for (let page = 1; page <= 3;) {
    console.log(page);
    page++;
}
~~~

An omitted condition acts like true, which can create a loop that never ends unless the body exits it. Beginners should usually keep all three expressions visible.

## Keep the counter in its scope

Declare a loop counter with let so it belongs to the loop:

~~~js
for (let index = 0; index < 3; index++) {
    console.log(index);
}
~~~

The index variable is not available after this loop. This prevents unrelated code from accidentally changing the counter.

## Stop early when a match is found

The break statement exits the loop immediately. It is useful when later repetitions are unnecessary.

~~~js
const codes = [12, 18, 23, 31];
let firstLargeCode;

for (let index = 0; index < codes.length; index++) {
    if (codes[index] > 20) {
        firstLargeCode = codes[index];
        break;
    }
}

console.log(firstLargeCode); // 23
~~~

The loop stops at 23 and does not inspect 31. The break statement gets its own chapter later.

## Use a nested for loop

A nested loop is useful when each item in one range must be paired with every item in another range.

~~~js
for (let row = 1; row <= 2; row++) {
    for (let column = 1; column <= 3; column++) {
        console.log("Row " + row + ", column " + column);
    }
}
~~~

The inner loop runs three times for each row, creating six pairs in total.

## Common mistakes

- Using less than or equal to the array length and trying to read one position past the end.
- Forgetting that an array starts at index zero.
- Updating in the wrong direction so the condition never becomes false.
- Adding a semicolon immediately after the for header, which makes the body separate from the loop.
- Declaring a counter with var when a loop-scoped let is clearer.
- Leaving the condition out without a deliberate exit.
- Resetting a total inside the loop instead of before it.

## Exercises with solutions

### Exercise 1 - Count from 1 to 6

Print every integer from 1 through 6.

**Solution**

~~~js
for (let number = 1; number <= 6; number++) {
    console.log(number);
}
~~~

### Exercise 2 - Print multiples of five

Print 5, 10, 15, 20, and 25.

**Solution**

~~~js
for (let multiple = 5; multiple <= 25; multiple += 5) {
    console.log(multiple);
}
~~~

### Exercise 3 - Read a list

Print each name in the array in order.

~~~js
const names = ["Ira", "Noah", "Zoya"];
~~~

**Solution**

~~~js
for (let index = 0; index < names.length; index++) {
    console.log(names[index]);
}
~~~

### Exercise 4 - Find a total

Add the values in the array and print the result.

~~~js
const values = [11, 4, 9];
~~~

**Solution**

~~~js
let total = 0;
for (let index = 0; index < values.length; index++) {
    total += values[index];
}
console.log(total); // 24
~~~

## Coding challenges with solutions

### Challenge 1 - Multiplication table

Print the 8 times table from 8 x 1 through 8 x 12.

**Solution**

~~~js
for (let factor = 1; factor <= 12; factor++) {
    console.log("8 x " + factor + " = " + 8 * factor);
}
~~~

### Challenge 2 - Find the highest value

Find the largest number in the array without using Math.max.

~~~js
const temperatures = [18, 25, 21, 29, 16];
~~~

**Solution**

~~~js
let highest = temperatures[0];

for (let index = 1; index < temperatures.length; index++) {
    if (temperatures[index] > highest) {
        highest = temperatures[index];
    }
}

console.log(highest); // 29
~~~

### Challenge 3 - Build a row of symbols

Use a loop to build a string containing seven plus signs, then print it once.

**Solution**

~~~js
let row = "";

for (let symbol = 1; symbol <= 7; symbol++) {
    row += "+";
}

console.log(row); // +++++++
~~~

## Chapter recap

- The start expression runs once.
- The condition is checked before each repetition.
- The update runs after each repetition.
- Use a less-than check to visit array positions from zero through length minus one.
- A loop counter declared with let is limited to the loop.
- Keep totals outside the loop and update them inside.
- Use a for loop when its counter makes the repetition clear.

| [Previous: Repeat Actions with JavaScript Loops](023-repeat-actions-with-javascript-loops.md) | [Next: Repeat While a Condition Is True](025-repeat-while-a-condition-is-true.md) |
| --- | ---: |
## References

- [for statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for)
