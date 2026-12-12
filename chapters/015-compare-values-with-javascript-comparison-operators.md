| [Previous: Store Calculation Results with Assignment Operators](014-store-calculation-results-with-assignment-operators.md) | [Next: Make Decisions with JavaScript if...else](016-make-decisions-with-javascript-if-else.md) |
| --- | ---: |

# 015 - Compare Values with JavaScript Comparison Operators

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 014. You should know JavaScript values, types, and basic operators.  
**Core idea:** Comparison operators test a relationship between values and return a boolean result: `true` or `false`.

## A comparison gives a boolean result

A comparison asks a question about two values. The answer is always a boolean.

~~~js
const completedLessons = 6;
const reachedGoal = completedLessons >= 5;

console.log(reachedGoal);
~~~

The expression `completedLessons >= 5` asks whether the completed lesson count is at least five. Since it is, `reachedGoal` is `true`.

## Compare values with the relational operators

Use these operators to compare which value is larger or whether two values meet a limit.

| Operator | Meaning | Example |
| --- | --- | --- |
| `>` | Greater than | `8 > 3` is `true` |
| `<` | Less than | `2 < 7` is `true` |
| `>=` | Greater than or equal to | `5 >= 5` is `true` |
| `<=` | Less than or equal to | `4 <= 6` is `true` |

~~~js
const score = 82;

console.log(score > 70);
console.log(score < 100);
console.log(score >= 82);
console.log(score <= 81);
~~~

The results are `true`, `true`, `true`, and `false`.

## Use strict equality for a reliable match

The strict equality operator `===` checks both value and type. The strict inequality operator `!==` returns true when the values or their types differ.

~~~js
console.log(12 === 12);
console.log(12 === "12");
console.log(12 !== "12");
~~~

The results are `true`, `false`, and `true`. The number `12` and the text `"12"` look similar, but they have different types.

### Loose equality can convert values

The equality operator `==` may convert values before comparing them. This can make its result surprising.

~~~js
console.log(12 == "12");
console.log(12 === "12");
~~~

The first result is `true` because `==` converts one value for the comparison. The second result is `false` because `===` checks type as well as value.

The inequality operators follow the same distinction: `!=` can convert values, while `!==` checks value and type without that loose conversion behavior.

~~~js
console.log(0 != false);
console.log(0 !== false);
~~~

The first result is `false` because loose equality treats zero and false as equal after conversion. The second result is `true` because a number and a boolean have different types. Prefer `===` and `!==` for ordinary comparisons.

## Compare text values

Strings can be compared with equality and relational operators. Relational string comparison follows character ordering, which can seem alphabetical for simple examples.

~~~js
console.log("A" < "B");
console.log("cat" === "cat");
console.log("cat" !== "dog");
~~~

The results are `true`, `true`, and `true`.

When both values are strings, JavaScript compares their characters from left to right. It does not compare a number written as text by its numeric value.

~~~js
console.log("20" < "5");
console.log(20 < 5);
~~~

The first result is `true` because the first character `"2"` comes before `"5"` in string ordering. The second result is `false` because the number 20 is greater than 5. Convert text to a number when the intended comparison is numeric.

~~~js
const firstInput = Number("20");
const secondInput = Number("5");

console.log(firstInput < secondInput);
~~~

Now the result is `false`, as expected for a numeric comparison.

## Comparing different types can convert values

Relational comparisons between a number and a numeric string usually convert the string to a number for the comparison.

~~~js
console.log(4 < "9");
console.log(4 > "9");
~~~

The results are `true` and `false`. This conversion behavior is one reason to keep input values in the correct type before comparing them.

An empty string converts to zero in a numeric comparison. A string that cannot become a number produces `NaN` during conversion, and relational comparisons with `NaN` return false.

~~~js
console.log(0 == "");
console.log(0 < "");
console.log(4 < "four");
console.log(4 > "four");
~~~

These results can surprise beginners. The first two are true because loose equality and relational comparison convert the empty string to zero. The final two are false because `"four"` cannot become a number for the relational comparison.

For user input, convert it explicitly and check whether the conversion produced a valid number before relying on the comparison.

~~~js
const ageText = "19";
const age = Number(ageText);

if (Number.isNaN(age)) {
    console.log("Enter an age using digits.");
} else {
    console.log(age >= 18);
}
~~~

The `if` statement is covered next. This example shows how an explicit conversion helps keep a comparison meaningful.

## NaN is not equal to itself

`NaN` means a value is not a usable number. Comparisons involving `NaN` are false, including equality with itself.

~~~js
const invalidNumber = Number("not a number");

console.log(invalidNumber === invalidNumber);
console.log(invalidNumber < 10);
console.log(Number.isNaN(invalidNumber));
~~~

The first two results are `false`. Use `Number.isNaN()` to check for `NaN` rather than comparing a value with itself.

## Objects compare by identity

Two separate object values do not become equal just because they contain the same properties. Each object has its own identity.

~~~js
const firstBook = { title: "Small Steps" };
const secondBook = { title: "Small Steps" };

console.log(firstBook === secondBook);
~~~

The result is `false` because these are two different objects. If two variables refer to the same object, strict equality is true.

~~~js
const originalBook = { title: "Small Steps" };
const selectedBook = originalBook;

console.log(originalBook === selectedBook);
~~~

The result is `true` because both variables refer to the same object.

## Use comparisons to guide a program

A comparison is often saved in a boolean variable or used to decide what the program should do.

~~~js
const minimumAge = 18;
const learnerAge = 20;
const canJoin = learnerAge >= minimumAge;

console.log(canJoin);
~~~

The comparison returns `true`. The next chapter shows how to use this kind of result with `if` and `else` to choose an action.

## Practice checks

1. Predict the result of `9 > 4`.
2. Predict the result of `5 <= 5`.
3. Explain what `===` checks that `==` may ignore.
4. Predict the result of `7 === "7"`.
5. Predict the result of `7 == "7"` and explain why it differs.
6. Choose the strict inequality operator for checking whether either value or type differs.
7. Explain why `"20" < "5"` can be true.
8. Convert two numeric strings to numbers before comparing them.
9. Explain why a comparison with a non-numeric string may return false.
10. Explain why `NaN === NaN` is false and name the method that checks for `NaN`.
11. Predict whether two separate objects with the same property values are strictly equal.
12. Explain why two variables pointing to the same object are strictly equal.
13. Identify a comparison that returns a boolean.
14. Explain why comparing input values without checking their types can lead to unexpected results.

## Exercises

1. Store a number in a variable and compare it with a larger and smaller number.
2. Compare a score with a passing score using `>=`.
3. Compare a learner's age with an age requirement using `>`, `<`, `>=`, and `<=`.
4. Compare two strings for strict equality and inequality.
5. Compare a number with a numeric string using both `==` and `===`.
6. Use `!=` and `!==` to compare zero with false, then explain the difference.
7. Compare the strings `"20"` and `"5"`, then convert both to numbers and compare again.
8. Compare a number with a non-numeric string and inspect the result.
9. Use `Number.isNaN()` to check a value created from invalid numeric text.
10. Create two objects with matching properties and compare them with `===`.
11. Assign one object to a second variable and compare the two variables with `===`.
12. Write a boolean variable that records whether a chosen value is within a minimum and maximum range.

## Coding challenges

### Challenge 1 - Score range checker

Store a learner's score, a minimum passing score, and a maximum possible score. Create boolean values for whether the score passes and whether it is within the valid range. Log each result.

### Challenge 2 - Compare normalized input

Start with two numeric values entered as strings. Convert them to numbers, then compare which is larger and whether they are equal. Also test what happens when one string contains non-numeric text, and check that result with `Number.isNaN()`.

### Challenge 3 - Profile matching

Create two separate profile objects with the same name and level. Compare them with `===`. Then assign the first profile to another variable and compare those references. Explain both results.

### Challenge 4 - Predict before running

Write a short script with at least eight comparisons. Include strict equality, loose equality, string ordering, a number compared with numeric text, a non-numeric string, and `NaN`. Write down each expected result before running the code, then explain any result that surprised you.

## Quick review

- Comparison operators return `true` or `false`.
- `>`, `<`, `>=`, and `<=` compare order or limits.
- Prefer `===` and `!==` because they check types as well as values.
- Loose equality `==` and `!=` can convert values before comparing them.
- Relational comparison between two strings follows string ordering, not numeric value.
- Convert input to the intended type before comparing it.
- Use `Number.isNaN()` to check for `NaN`.
- Separate objects with matching properties are not strictly equal unless they are the same object.

| [Previous: Store Calculation Results with Assignment Operators](014-store-calculation-results-with-assignment-operators.md) | [Next: Make Decisions with JavaScript if...else](016-make-decisions-with-javascript-if-else.md) |
| --- | ---: |
## References

- [Equality comparisons and sameness](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)
