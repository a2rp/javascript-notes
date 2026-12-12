| [Previous: Keep Bindings Fixed with const](010-keep-bindings-fixed-with-const.md) | [Next: Combine Values with JavaScript Operators](012-combine-values-with-javascript-operators.md) |
| --- | ---: |

# 011 - Understand JavaScript Data Types

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 010. You should know how to declare variables with `let` and `const`.  
**Core idea:** A value's data type tells JavaScript what kind of information it represents and which operations make sense for it.

## Values have types

Variables hold values, and those values have types. For example, a name is usually text, a score is a number, and whether a task is complete is a true-or-false value.

~~~js
const learnerName = "Mira";
const lessonsCompleted = 4;
const hasFinishedBasics = false;

console.log(learnerName);
console.log(lessonsCompleted);
console.log(hasFinishedBasics);
~~~

JavaScript is dynamically typed. You do not write a type before a variable name. A variable declared with `let` can later hold a value of a different type, although keeping a variable's purpose consistent usually makes code easier to understand.

~~~js
let response = "Waiting for an answer";
response = 42;

console.log(response);
~~~

This is allowed, but the variable now represents a number instead of a string. Prefer a clear variable purpose and avoid changing types without a reason.

## The main types at a glance

JavaScript has seven primitive types and the broader object type. The primitive types are `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, and `null`. Arrays, ordinary objects, and dates are objects.

| Type | What it represents | Example |
| --- | --- | --- |
| String | Text | `"Good morning"` |
| Number | Integers and decimal numbers | `18`, `4.75` |
| BigInt | Very large whole numbers | `9007199254740993n` |
| Boolean | A true-or-false value | `true`, `false` |
| Undefined | A value that has not been assigned | `undefined` |
| Null | An intentional absence of a value | `null` |
| Symbol | A unique identifier | `Symbol("key")` |
| Object | A collection or structured value | `{ title: "Notebook" }` |

Functions are callable objects with their own behavior. `typeof` reports `"function"` for a function, which is a useful special result to know.

## Strings represent text

A string is text written inside quotes. Use single quotes or double quotes, and keep the quote marks around the value consistent.

~~~js
const firstName = "Mira";
const greeting = 'Welcome to JavaScript';
const sentence = "Mira's first lesson is about values.";
const quotedWord = 'She said, "hello."';

console.log(firstName);
console.log(greeting);
console.log(sentence);
console.log(quotedWord);
~~~

The outside quote style lets the other kind of quote appear inside the text. If the inside text needs the same quote character as the outside, escape it with a backslash.

~~~js
const message = "The sign says, \"Keep learning.\"";
console.log(message);
~~~

An empty string is still a string value. It is different from a variable that has no value.

~~~js
const emptyLabel = "";

console.log(typeof emptyLabel);
console.log(emptyLabel.length);
~~~

The type is `"string"`, and the length is `0`.

## Numbers represent quantities

JavaScript uses the `number` type for both whole numbers and decimal numbers.

~~~js
const bookCount = 12;
const price = 19.95;
const temperature = -3;

console.log(typeof bookCount);
console.log(typeof price);
console.log(typeof temperature);
~~~

All three values have type `"number"`. A decimal point is optional when the value is a whole number.

### Exponential notation

Large or very small numbers can use exponential notation. The `e` means a power of ten.

~~~js
const largeAmount = 2e3;
const tinyAmount = 5e-2;

console.log(largeAmount);
console.log(tinyAmount);
~~~

`2e3` is `2000`, and `5e-2` is `0.05`.

JavaScript also has special numeric values. `NaN` means a calculation did not produce a usable number, but its type is still `number`.

~~~js
const notANumber = 0 / 0;

console.log(notANumber);
console.log(typeof notANumber);
~~~

`NaN` is unusual because it is not equal to itself. A later chapter will cover number operations in more detail.

## BigInt represents very large whole numbers

The regular `number` type cannot represent every very large integer exactly. `BigInt` can represent integers beyond the safe integer range.

~~~js
const hugeCount = 9007199254740993n;
const anotherHugeCount = BigInt("9007199254740993");

console.log(hugeCount);
console.log(typeof anotherHugeCount);
~~~

An integer literal becomes a `BigInt` when it ends in `n`. You can also create one with `BigInt()` from an integer or integer text. Do not add a `BigInt` directly to a regular `number`; convert deliberately so the type and precision are clear.

## Booleans represent yes-or-no states

A boolean has exactly two possible values: `true` and `false`. Use booleans for states such as whether a menu is open or a form is valid.

~~~js
const isMenuOpen = false;
const hasValidEmail = true;

console.log(typeof isMenuOpen);
console.log(hasValidEmail);
~~~

Comparisons also produce booleans.

~~~js
const completed = 6;
const goal = 10;

const reachedGoal = completed >= goal;
console.log(reachedGoal);
~~~

The result is `false` because six is less than ten. Conditions and comparison operators will be covered in later chapters.

## Undefined means no value was assigned

When a `let` variable is declared without an initial value, JavaScript gives it the value `undefined`.

~~~js
let selectedChapter;

console.log(selectedChapter);
console.log(typeof selectedChapter);
~~~

The first result is `undefined`, and the type is `"undefined"`. You can also explicitly assign `undefined`, but it is usually clearer to use `null` when you intentionally want to show that a value is absent.

## Null means intentionally empty

Use `null` to represent an intentional absence of a value, such as a search result that has not been selected yet.

~~~js
let selectedBook = null;

console.log(selectedBook);
console.log(typeof selectedBook);
~~~

The value is `null`. JavaScript reports `"object"` for `typeof null` because of a long-standing language quirk. This does not make `null` an object. Test for it by comparing directly with `null`:

~~~js
if (selectedBook === null) {
    console.log("No book is selected yet.");
}
~~~

An empty string, `undefined`, and `null` are different values. Choose the one that matches what the program means.

~~~js
const blankText = "";
let notProvided;
const intentionallyMissing = null;

console.log(typeof blankText);
console.log(typeof notProvided);
console.log(typeof intentionallyMissing);
~~~

The empty text is a string. The unassigned variable is undefined. The intentional absence is null, even though `typeof` has the historical result `"object"` for it.

## Objects group related information

An object stores related information as named properties. Each property has a key and a value.

~~~js
const lesson = {
    title: "JavaScript values",
    chapter: 11,
    isPublished: true,
};

console.log(lesson.title);
console.log(lesson.chapter);
console.log(lesson.isPublished);
~~~

The property values can have different types. This makes an object useful for describing one thing with several details.

### Arrays store ordered lists

An array is an object type for an ordered list of values. The positions are numbered starting at zero.

~~~js
const topics = ["strings", "numbers", "booleans"];

console.log(topics[0]);
console.log(topics[1]);
console.log(typeof topics);
~~~

The first item is at index `0`. `typeof` reports `"object"` for arrays, so use `Array.isArray()` when your code needs to check specifically for an array.

~~~js
console.log(Array.isArray(topics));
~~~

### Dates are objects too

JavaScript date values are created from the `Date` object. A date object represents a point in time.

~~~js
const courseStart = new Date("2026-01-15");

console.log(courseStart);
console.log(typeof courseStart);
~~~

`typeof` reports `"object"` for a date. Using a date safely requires learning its methods, which comes later.

## Symbols create unique identifiers

A symbol is a primitive value that is unique, even when two symbols use the same description.

~~~js
const firstKey = Symbol("record key");
const secondKey = Symbol("record key");

console.log(firstKey === secondKey);
console.log(typeof firstKey);
~~~

The comparison is `false` because each call creates a different symbol. Symbols are useful for specialized object keys and are less common in beginner code, but they are one of JavaScript's primitive types.

## Use typeof to inspect a value's type

The `typeof` operator returns a string describing the type of a value.

~~~js
const visitorName = "Mira";
const visitorCount = 3;
const isReturningVisitor = true;

console.log(typeof visitorName);
console.log(typeof visitorCount);
console.log(typeof isReturningVisitor);
console.log(typeof missingValue);
~~~

The first three results are `"string"`, `"number"`, and `"boolean"`. The final one is `"undefined"` because `missingValue` was never declared. Reading an undeclared variable causes a `ReferenceError`, so do not run the final line as written. To inspect an undefined value safely, declare it first:

~~~js
let missingValue;
console.log(typeof missingValue);
~~~

Here are common `typeof` results:

| Value | `typeof` result |
| --- | --- |
| `"hello"` | `"string"` |
| `42` | `"number"` |
| `9007199254740993n` | `"bigint"` |
| `false` | `"boolean"` |
| `undefined` | `"undefined"` |
| `Symbol("id")` | `"symbol"` |
| `null` | `"object"` due to a historical quirk |
| `{}` | `"object"` |
| `[]` | `"object"` |
| A function | `"function"` |

Remember that `typeof` is useful but does not distinguish arrays from ordinary objects, and its result for `null` is surprising. Use `Array.isArray()` to check for arrays.

## Practice checks

1. Name the type of a value written as `"hello"`.
2. Name the type shared by `7` and `7.5`.
3. List the seven primitive types.
4. Explain how an empty string differs from `undefined`.
5. Explain when `null` is useful and what surprising result `typeof null` returns.
6. Predict the result of `typeof true`.
7. Predict the result of `typeof 8n`.
8. Explain why an array is an object type even though it stores a list.
9. Describe what an object property contains.
10. Predict the value of `typeof (0 / 0)`.
11. Explain why two symbols created with the same description are still unique.
12. Choose a type for a person's display name, number of books, and membership status.
13. Explain why `typeof` is not enough to identify an array.
14. Describe what dynamically typed means in JavaScript.

## Exercises

1. Create variables for a learner name, age, and active-course status. Log each value and its type.
2. Create one string with single quotes and another with double quotes. Put an apostrophe inside one of them without breaking the string.
3. Make an empty string and an unassigned `let` variable. Log both values and their types.
4. Store an integer and a decimal in separate variables. Confirm both values have type `number`.
5. Write two numbers using exponential notation and predict their ordinary decimal values.
6. Create a boolean that records whether a lesson is complete, then log a comparison that produces another boolean.
7. Declare a variable without a value. Log its value and type, then assign a value and inspect it again.
8. Store `null` in a variable. Compare it directly with `null` and inspect its `typeof` result.
9. Create an object describing a book with a title, page count, and availability boolean.
10. Create an array of three course topics and check it with `Array.isArray()`.
11. Create two symbols with the same description and compare them.
12. Write a short explanation of why `typeof null` returning `"object"` does not mean null is an object.

## Coding challenges

### Challenge 1 - Learner snapshot

Create an object for a learner with a name, completed lesson count, active status, and a list of current topics. Log each property and use `typeof` for the name, count, and status. Use `Array.isArray()` for the topic list.

### Challenge 2 - Empty, missing, or selected

Represent three search states: a query containing empty text, a result variable that has not been assigned, and a selected result intentionally set to `null`. Log each value and type. Add comments that explain the meaning of each state.

### Challenge 3 - Type inspection desk

Create one value of each primitive type and an object containing related course details. Log each value beside its `typeof` result. Include an array and a function, then explain the special results for `null`, arrays, and functions.

## Quick review

- A data type describes the kind of value a variable holds.
- JavaScript has the primitive types string, number, bigint, boolean, undefined, symbol, and null.
- Objects include ordinary objects, arrays, and dates.
- An empty string is not the same as `undefined` or `null`.
- `typeof` returns a string, but `typeof null` is the historical exception that returns `"object"`.
- Use `Array.isArray()` to identify an array.

| [Previous: Keep Bindings Fixed with const](010-keep-bindings-fixed-with-const.md) | [Next: Combine Values with JavaScript Operators](012-combine-values-with-javascript-operators.md) |
| --- | ---: |
## References

- [JavaScript data types and data structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Data_structures)
