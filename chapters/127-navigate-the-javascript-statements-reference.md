# Chapter 127 - Navigate the JavaScript Statements Reference

| Previous | Next |
| --- | --- |
| [Find JavaScript Features in the Alphabetic Reference](126-find-javascript-features-in-the-alphabetic-reference.md) | [Avoid Reserved Words as Identifiers](128-avoid-reserved-words-as-identifiers.md) |

A statement performs an action in a JavaScript program. A statement reference helps you look up syntax and rules for declarations, decisions, loops, functions, and error handling.

## Recognize common statement groups

- Declarations create bindings: `const`, `let`, and `class`.
- Control flow chooses or repeats work: `if`, `switch`, `for`, and `while`.
- Function flow returns or stops work: `return`, `break`, and `continue`.
- Error handling uses `try`, `catch`, `finally`, and `throw`.
- Other statements include `import`, `export`, and `debugger`.

~~~js
const scores = [82, 95, 73];
let total = 0;

for (const score of scores) {
    if (score < 0) continue;
    total += score;
}

console.log(total);
~~~

## Look up syntax and restrictions

When a statement is unfamiliar, check where it can appear, whether it creates a scope, and whether it changes control flow. For example, `break` can exit a loop or switch, but `return` exits a function.

~~~js
function firstPositive(values) {
    for (const value of values) {
        if (value > 0) return value;
    }
    return null;
}
~~~

## Statements and expressions

An expression produces a value. A statement performs an action. Some syntax can be used in different roles depending on context.

~~~js
const total = 4 + 5; // expression 4 + 5 produces a value
if (total > 8) {     // if statement controls which block runs
    console.log("Large total");
}
~~~

## Exercises with answers

1. **Which statement exits a function and can provide a value to its caller?**

   `return`.

2. **Which statements are used together to handle an exception?**

   `try` and `catch`, with optional `finally`.

3. **Does the expression `4 + 5` perform an action or produce a value?**

   It produces the value `9`.

### Coding challenge with solution

Write a function that scans a list, skips negative values, and returns the first value above a limit.

~~~js
function findAboveLimit(values, limit) {
    for (const value of values) {
        if (value < 0) continue;
        if (value > limit) return value;
    }
    return null;
}

console.log(findAboveLimit([-3, 4, 9, 12], 8)); // 9
~~~

| Previous | Next |
| --- | --- |
| [Find JavaScript Features in the Alphabetic Reference](126-find-javascript-features-in-the-alphabetic-reference.md) | [Avoid Reserved Words as Identifiers](128-avoid-reserved-words-as-identifiers.md) |
## References

- [JavaScript statements and declarations](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements)
