| [Previous: Change Variable Values with let](009-change-variable-values-with-let.md) | [Next: Understand JavaScript Data Types](011-understand-javascript-data-types.md) |
| --- | ---: |

# 010 - Keep Bindings Fixed with const

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 009. You should know how to declare variables and when a value needs reassignment.  
**Core idea:** `const` creates a block-scoped binding that must be initialized once and cannot later be assigned a different value.

## Declare a value that should stay assigned

Use `const` when a variable name should keep pointing to its original value for the rest of its scope.

~~~js
const siteName = "Bright Path Library";
console.log(siteName);
~~~

The name `siteName` is bound to the string value when the declaration runs. A later assignment to `siteName` is not allowed.

~~~js
const siteName = "Bright Path Library";
siteName = "City Reading Room";
~~~

This example causes a `TypeError`. Do not run it as part of a working program. If the name needs a new value later, declare it with `let` instead.

## Give const a value when you declare it

A `const` declaration must receive an initial value. It cannot be declared first and filled in later.

~~~js
const maximumAttempts = 3;
~~~

This declaration is invalid because it has no initial value:

~~~js
const maximumAttempts;
~~~

Use `let` for a value that will be assigned later or reassigned. Choose `const` when the binding can be established immediately and should remain assigned to that value.

## Do not redeclare a const in the same scope

You cannot declare another `const` with the same name in the same scope.

~~~js
const language = "JavaScript";
const language = "HTML";
~~~

The second declaration is an error. A `const` binding cannot be reassigned either, so this is not a fix:

~~~js
const language = "JavaScript";
language = "HTML";
~~~

If two parts of a program need the same short variable name, separate block scopes can give each declaration its own scope. Clear names are often easier for beginners to follow.

## const has block scope

A `const` declared inside braces is available only inside those braces. The braces can belong to an `if` statement, a loop, or a standalone block.

~~~js
{
    const sectionTitle = "Getting started";
    console.log(sectionTitle);
}
~~~

The log can read `sectionTitle` because it runs inside the block. Code after the closing brace cannot access that binding.

~~~js
{
    const sectionTitle = "Getting started";
}

console.log(sectionTitle);
~~~

The final line causes a `ReferenceError`: `sectionTitle` is outside its scope. Like `let`, `const` is block-scoped.

## Read a const only after its declaration

Although JavaScript processes declarations as part of entering a scope, a `const` cannot be read before its declaration runs. The time between entering the scope and reaching the declaration is called the temporal dead zone.

~~~js
console.log(theme);
const theme = "night";
~~~

This causes a `ReferenceError`. Put the declaration before the first use:

~~~js
const theme = "night";
console.log(theme);
~~~

This rule helps make the order of a program explicit. It also applies to `let`.

## const prevents reassignment, not every change

`const` protects the binding. For a primitive value such as a string or number, there is no way to change the value in place, so the variable continues to represent the same value.

For an array or object, the binding points to a collection. You can update the collection's contents while keeping the same binding.

~~~js
const readingList = ["HTML", "CSS"];
readingList.push("JavaScript");

console.log(readingList);
~~~

The array now contains three items. The name `readingList` still points to the same array.

You can also update an object's property:

~~~js
const learner = {
    name: "Asha",
    completedLessons: 2,
};

learner.completedLessons = 3;
console.log(learner.completedLessons);
~~~

The property changes, while `learner` remains bound to the same object.

You cannot replace the array or object with a different one using the same `const` binding:

~~~js
const readingList = ["HTML", "CSS"];
readingList = ["JavaScript"];
~~~

That assignment causes a `TypeError`. To prevent changes to an object's contents, additional techniques are needed. `const` alone does not make an object or array immutable.

## Choose const or let by asking one question

Ask whether the variable needs to be assigned a different value later.

~~~js
const courseTitle = "JavaScript basics";
let completedLessons = 0;

completedLessons = completedLessons + 1;

console.log(courseTitle);
console.log(completedLessons);
~~~

`courseTitle` keeps its assigned value, so it uses `const`. `completedLessons` changes as the learner progresses, so it uses `let`.

A common modern style is to begin with `const` and use `let` when reassignment is part of the program. This makes changing values easier to spot. It does not mean every value must use `const`.

## const and var at a glance

| Declaration | Can be reassigned | Scope | Must have an initial value |
| --- | --- | --- | --- |
| `const` | No | Block | Yes |
| `let` | Yes | Block | No |
| `var` | Yes | Function | No |

For new beginner examples, use `const` for a binding that stays assigned and `let` for a binding that needs reassignment. Older code may use `var`, but it follows different scope and redeclaration rules.

## Practice checks

1. Explain what a `const` declaration protects.
2. Identify why a `const` declaration must include an initial value.
3. Predict what happens when code assigns a new string to an existing `const` variable.
4. Explain why a second `const` declaration with the same name in one scope is an error.
5. Mark the block where a `const` variable can be read.
6. Predict what happens when a variable is read before its `const` declaration.
7. Explain the term temporal dead zone in your own words.
8. Predict whether `array.push("new item")` is allowed when `array` was declared with `const`.
9. Predict whether assigning a different array to that same variable is allowed.
10. Explain how an object's property can change while its `const` binding stays the same.
11. Choose `let` or `const` for a value that changes after each click.
12. Choose `let` or `const` for a page heading that stays the same.
13. Describe one difference between the scope of `const` and `var`.
14. Explain why `const` does not automatically make an object immutable.

## Exercises

1. Declare a constant named `courseName` with the value `JavaScript Foundations` and display it.
2. Declare `const startingLevel = 1` and use it in a sentence logged to the console.
3. Write a `const` declaration without a value, then explain the error and correct it.
4. Create a block with a `const` variable and log it inside the block.
5. Try to read that block variable after the closing brace, observe the error, and move the log to the correct scope.
6. Create a `const` array of three topics and add a fourth topic with `push`.
7. Create a `const` object for a learner and update its `completedLessons` property.
8. Attempt to assign a new array to the array variable, then explain why the assignment fails.
9. Write a `const` declaration after a console statement that uses it, then reorder the statements so the program works.
10. Create one constant for a fixed lesson title and one `let` variable for a changing lesson count.
11. Review a short script and change each declaration to `const` or `let` based on whether its binding is reassigned.
12. In your own words, explain the difference between changing an object's property and reassigning its variable.

## Coding challenges

### Challenge 1 - Fixed course details

Create constants for a course title, instructor name, and total lesson count. Log a short course summary. Add a `let` variable for lessons completed, increase it once, and log the updated progress.

### Challenge 2 - Editable reading list

Create a constant array with three learning topics. Add two more topics and display the complete list. Then, in a separate commented-out example, show the kind of reassignment that would fail and explain why.

### Challenge 3 - Learner profile update

Create a constant object with a learner's name, current level, and completed lesson count. Update the completed lesson count and display the object. Explain why changing a property is allowed but replacing the whole object is not.

### Challenge 4 - Scope and declaration order

Write a small program with a `const` inside an `if` block. Log the value in the block, then add a commented-out attempt to read it outside. Also make sure every valid use comes after its declaration.

## Quick review

- `const` creates a block-scoped binding that cannot be reassigned.
- A `const` declaration must include an initial value.
- Do not redeclare a `const` with the same name in the same scope.
- Declare it before the first line that reads it.
- Arrays and objects declared with `const` can have their contents updated, but their bindings cannot point to a replacement collection.
- Use `let` when the binding needs reassignment.

| [Previous: Change Variable Values with let](009-change-variable-values-with-let.md) | [Next: Understand JavaScript Data Types](011-understand-javascript-data-types.md) |
| --- | ---: |
## References

- [const declaration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const)
