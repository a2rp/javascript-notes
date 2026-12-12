| [Previous: Calculate with JavaScript Arithmetic Operators](013-calculate-with-javascript-arithmetic-operators.md) | [Next: Compare Values with JavaScript Comparison Operators](015-compare-values-with-javascript-comparison-operators.md) |
| --- | ---: |

# 014 - Store Calculation Results with Assignment Operators

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 013. You should know how to declare variables and use arithmetic operators.  
**Core idea:** Assignment operators put a value in a variable or update its current value using a calculation.

## The assignment operator stores a value

The equals sign `=` assigns the value on its right to the variable on its left.

~~~js
let weeklyGoal = 12;
weeklyGoal = 15;

console.log(weeklyGoal);
~~~

The first line initializes `weeklyGoal` with `12`. The next line assigns `15` to the same variable, replacing the old value.

The right side can be a value or an expression:

~~~js
const chaptersRead = 4;
const chaptersPlanned = 3;
let totalChapters = chaptersRead + chaptersPlanned;

console.log(totalChapters);
~~~

JavaScript calculates the expression on the right, then stores its result in `totalChapters`.

## Assignment needs a variable that can change

Use `let` for a variable that receives a different value later. A `const` binding cannot be assigned a new value after it has been initialized.

~~~js
let currentScore = 0;
currentScore = 10;

console.log(currentScore);
~~~

This works because `currentScore` was declared with `let`.

~~~js
const courseTitle = "JavaScript basics";
courseTitle = "JavaScript practice";
~~~

The reassignment above causes a `TypeError`. Use `const` when the binding should stay assigned, and use `let` when the assignment needs to update it.

## Compound assignment updates the current value

Compound assignment combines an arithmetic operation with assignment. For example, `points += 4` means add four to the current value of `points` and store the result back in `points`.

~~~js
let points = 10;
points += 4;
console.log(points);
~~~

The result is `14`. This is a shorter way to write `points = points + 4`.

| Operator | Example | Equivalent assignment |
| --- | --- | --- |
| `+=` | `score += 2` | `score = score + 2` |
| `-=` | `score -= 2` | `score = score - 2` |
| `*=` | `score *= 2` | `score = score * 2` |
| `/=` | `score /= 2` | `score = score / 2` |
| `%=` | `score %= 2` | `score = score % 2` |
| `**=` | `score **= 2` | `score = score ** 2` |

Each one reads the current value, performs the operation, and assigns the result back to the same variable.

~~~js
let balance = 20;
balance += 5;
balance -= 3;
balance *= 2;
balance /= 4;

console.log(balance);
~~~

The value changes in order: `20`, `25`, `22`, `44`, then `11`.

## Add text with +=

The `+=` operator also works with strings. It joins the right-hand text to the current string and stores the new string back in the variable.

~~~js
let notice = "Today's topic: ";
notice += "assignment operators";

console.log(notice);
~~~

The result is `Today's topic: assignment operators`. The variable uses `let` because its value is reassigned.

## Logical assignment operators

Logical assignment operators update a variable only when its current value meets a condition. They are concise, so understand the condition before using them.

| Operator | Assigns the right side when the current value is... |
| --- | --- |
| `&&=` | truthy |
| `||=` | falsy |
| `??=` | `null` or `undefined` |

### Use &&= when the current value is truthy

The `&&=` operator only performs the assignment when the variable's current value is truthy. If it is falsy, the original value stays.

~~~js
let accessStatus = true;
accessStatus &&= "Allowed";

console.log(accessStatus);
~~~

Since `true` is truthy, the variable receives `"Allowed"`.

~~~js
let accessStatus = false;
accessStatus &&= "Allowed";

console.log(accessStatus);
~~~

Since `false` is falsy, the assignment is skipped and `accessStatus` stays `false`.

### Use ||= when the current value is falsy

The `||=` operator assigns a fallback only when the current value is falsy.

~~~js
let displayName = "";
displayName ||= "Guest";

console.log(displayName);
~~~

An empty string is falsy, so `displayName` becomes `"Guest"`.

Be careful: `0`, `false`, and `""` are also falsy. `||=` will replace them too.

~~~js
let savedPage = 0;
savedPage ||= 1;

console.log(savedPage);
~~~

The result is `1`. If zero is a meaningful value and should stay unchanged, `||=` is not a good fit.

### Use ??= only for a missing value

The `??=` operator assigns a fallback only when the current value is `null` or `undefined`. It keeps other values, including `0`, `false`, and an empty string.

~~~js
let savedPage = 0;
savedPage ??= 1;

console.log(savedPage);
~~~

The result stays `0`, because zero is neither `null` nor `undefined`.

~~~js
let selectedTheme;
selectedTheme ??= "light";

console.log(selectedTheme);
~~~

`selectedTheme` had the value `undefined`, so it receives `"light"`.

Choose between `||=` and `??=` based on meaning. Use `||=` when every falsy value should be replaced. Use `??=` when only a missing value should be replaced.

## Keep the assignment steps easy to follow

An assignment should make it clear which variable changes and what value it receives. Prefer a separate statement over a complicated expression with several assignments.

~~~js
let completed = 2;
completed += 1;
const status = "Lessons completed: " + completed;

console.log(status);
~~~

This is easier to read than hiding several changes inside one long line. Use descriptive variable names and keep the calculation close to the assignment.

## A short note about the spread operator

The three dots `...` can expand the items in an iterable, such as a string or array, into separate values in some contexts. This is called spread syntax. It is a different job from assigning a value with `=`.

~~~js
const topicLetters = [..."JS"];
console.log(topicLetters);
~~~

The result is an array with the two string items `"J"` and `"S"`. Spread syntax has several uses and will make more sense when arrays and objects are covered in detail.

## Practice checks

1. Explain what the equals sign does in an assignment.
2. Identify which side of an assignment contains the value to store.
3. Rewrite `points = points + 3` with a compound assignment operator.
4. Predict the result of `score = 10; score -= 4`.
5. Explain why a `const` variable cannot be updated with `+=`.
6. Describe how `+=` works when the variable contains a string.
7. Which logical assignment operator assigns when the current value is truthy?
8. Which logical assignment operator assigns when the current value is falsy?
9. Which logical assignment operator checks only for `null` or `undefined`?
10. Predict what happens to `0` when `count ||= 5` runs.
11. Predict what happens to `0` when `count ??= 5` runs.
12. Name three values that are falsy and would be replaced by `||=`.
13. Explain when a fallback with `??=` is preferable to `||=`.
14. Explain why `...` is not an assignment operator.

## Exercises

1. Declare a `let` variable for a daily reading goal and assign it a new value.
2. Store the sum of two variables in a third variable using `=`.
3. Start a counter at 5 and update it with `+=`, `-=`, and `*=` on separate lines.
4. Use `/=` to divide a stored total by a number of groups.
5. Use `%=` to store the remainder left after dividing a value.
6. Use `**=` to square a variable's current numeric value.
7. Start with a short sentence in a `let` variable and append another phrase with `+=`.
8. Use `||=` to give an empty display name a fallback value.
9. Use `??=` to give an unassigned variable a fallback value.
10. Compare how `||=` and `??=` treat `0`, `false`, and `""`.
11. Create an `&&=` example that updates a truthy value and another that leaves a falsy value unchanged.
12. Review a short script and replace repeated arithmetic assignments with the correct compound operators.

## Coding challenges

### Challenge 1 - Update a study total

Create a `let` variable for completed study minutes. Add one session with `+=`, subtract a break with `-=`, and multiply the remaining total by a chosen factor with `*=`. Log the value after each update.

### Challenge 2 - Optional profile details

Create variables for a display name, an optional biography, and a page preference. Use `||=` to supply a fallback for an empty display name. Use `??=` for the biography and page preference, making sure a valid value of `0` stays unchanged.

### Challenge 3 - Choose the right fallback

Create variables with the values `0`, `false`, an empty string, `null`, and `undefined`. Apply `||=` to copies of them and `??=` to another set of copies. Display the results and explain which values each operator replaces.

### Challenge 4 - Build a course notice

Start with an empty `let` string. Append a course name, a separator, and a lesson count using `+=`. Log the completed notice and its type.

## Quick review

- `=` assigns the right-side value to the variable on the left.
- Compound arithmetic assignment updates a variable using its current value.
- `+=` can also join strings.
- `&&=` assigns when the current value is truthy.
- `||=` assigns when the current value is falsy, including `0`, `false`, and `""`.
- `??=` assigns only when the current value is `null` or `undefined`.
- Assignment operators update a variable, so the binding must be declared with `let` when it changes.
- Spread syntax `...` expands iterable items and is not the same as assignment.

| [Previous: Calculate with JavaScript Arithmetic Operators](013-calculate-with-javascript-arithmetic-operators.md) | [Next: Compare Values with JavaScript Comparison Operators](015-compare-values-with-javascript-comparison-operators.md) |
| --- | ---: |
## References

- [Assignment operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Assignment)
