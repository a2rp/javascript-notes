| [Previous: Stop a Loop or Switch with break](026-stop-a-loop-or-switch-with-break.md) | [Next: Understand How JavaScript Controls Program Flow](028-understand-how-javascript-controls-program-flow.md) |
| --- | ---: |

# 027 - Skip an Iteration with continue

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 026. You should know for and while loops, conditions, and break.  
**Core idea:** The continue statement skips the rest of the current loop iteration and begins the next one.

## Skip selected values

Use continue when most iterations should run, but a specific case should be skipped.

~~~js
for (let number = 1; number <= 5; number++) {
    if (number === 3) {
        continue;
    }

    console.log(number);
}
~~~

This prints 1, 2, 4, and 5. When number is 3, the remaining body is skipped and the loop proceeds to the next iteration.

## Compare continue with break

Continue keeps the loop going. Break ends the loop.

~~~js
for (let number = 1; number <= 5; number++) {
    if (number === 3) {
        break;
    }
    console.log(number);
}
~~~

This prints only 1 and 2 because break exits the loop when the counter reaches 3.

## Skip a value while filtering a list

~~~js
const scores = [12, 0, 18, 15, 0, 20];

for (let index = 0; index < scores.length; index++) {
    if (scores[index] === 0) {
        continue;
    }

    console.log("Recorded score: " + scores[index]);
}
~~~

The zero values are ignored, while the other scores are printed.

## Continue in a while loop

With a while loop, update the condition value before continue. Otherwise the loop may repeat the same value forever.

~~~js
let number = 0;

while (number < 5) {
    number++;

    if (number === 3) {
        continue;
    }

    console.log(number);
}
~~~

This prints 1, 2, 4, and 5. The counter update happens before continue, so the condition can still progress.

## Continue in a for loop

In a for loop, continue moves to the update expression, then the condition is checked again.

~~~js
for (let item = 1; item <= 4; item++) {
    if (item === 2) {
        continue;
    }
    console.log("Item " + item);
}
~~~

The update expression still runs after continue, which prevents the counter from getting stuck.

## Skip several values with a condition

~~~js
for (let number = 1; number <= 10; number++) {
    if (number % 2 === 0) {
        continue;
    }
    console.log(number);
}
~~~

This prints only odd numbers. The condition checks whether the remainder after division by 2 is zero.

## Continue with a label in nested loops

An ordinary continue applies to the nearest loop. A label can tell JavaScript to continue an outer loop, though this advanced pattern should be used sparingly.

~~~js
outer: for (let row = 1; row <= 3; row++) {
    for (let column = 1; column <= 3; column++) {
        if (column === 2) {
            continue outer;
        }
        console.log(row, column);
    }
}
~~~

When column reaches 2, JavaScript skips the rest of the inner loop and starts the next row. Labels can make nested control flow harder to follow, so prefer a simpler structure when possible.

## Common mistakes

- Expecting continue to stop the whole loop. Use break to exit.
- Putting statements after continue and expecting them to run in that iteration.
- In a while loop, continuing before updating the value used by the condition.
- Using continue when an if...else would be clearer.
- Using a label when the nearest loop is the one you meant to continue.

## Exercises with solutions

### Exercise 1 - Skip four

Print numbers from 1 through 6, except 4.

**Solution**

~~~js
for (let number = 1; number <= 6; number++) {
    if (number === 4) {
        continue;
    }
    console.log(number);
}
~~~

### Exercise 2 - Print positive values

Skip values that are zero or less.

~~~js
const values = [3, -2, 0, 8, -1];
~~~

**Solution**

~~~js
for (let index = 0; index < values.length; index++) {
    if (values[index] <= 0) {
        continue;
    }
    console.log(values[index]);
}
~~~

### Exercise 3 - Skip multiples of three

Print the numbers from 1 to 10 except multiples of 3.

**Solution**

~~~js
for (let number = 1; number <= 10; number++) {
    if (number % 3 === 0) {
        continue;
    }
    console.log(number);
}
~~~

## Coding challenges with solutions

### Challenge 1 - Count valid words

Print only words with at least four characters.

~~~js
const words = ["map", "tree", "sun", "cloud", "sky"];
~~~

**Solution**

~~~js
for (let index = 0; index < words.length; index++) {
    if (words[index].length < 4) {
        continue;
    }
    console.log(words[index]);
}
~~~

### Challenge 2 - Add only positive numbers

Use continue to skip zero and negative values, then calculate and print the total of positive values.

~~~js
const amounts = [5, -2, 7, 0, 3];
~~~

**Solution**

~~~js
let total = 0;

for (let index = 0; index < amounts.length; index++) {
    if (amounts[index] <= 0) {
        continue;
    }
    total += amounts[index];
}

console.log(total); // 15
~~~

### Challenge 3 - Print a number pattern

Print numbers 1 through 12, but skip numbers divisible by 2 or 5.

**Solution**

~~~js
for (let number = 1; number <= 12; number++) {
    if (number % 2 === 0 || number % 5 === 0) {
        continue;
    }
    console.log(number);
}
~~~

## Chapter recap

- continue skips the rest of one iteration and proceeds to the next.
- break exits the loop entirely.
- A for loop still performs its update after continue.
- A while loop must update its condition value before continuing.
- An ordinary continue targets the nearest loop.
- Labeled continue can target an outer loop, but should be used sparingly.

| [Previous: Stop a Loop or Switch with break](026-stop-a-loop-or-switch-with-break.md) | [Next: Understand How JavaScript Controls Program Flow](028-understand-how-javascript-controls-program-flow.md) |
| --- | ---: |
## References

- [continue statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/continue)
