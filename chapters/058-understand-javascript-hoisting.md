# Chapter 058 - Understand JavaScript Hoisting

| Previous | Next |
| --- | --- |
| [Use Code Blocks and Block Scope](057-use-code-blocks-and-block-scope.md) | [Choose Between var, let, and const](059-choose-between-var-let-and-const.md) |

JavaScript processes declarations before running statements in their scope. This behavior is often described as hoisting. It does not mean every declaration can safely be used before its line appears.

## Function declarations

Function declarations can be called before their declaration in the same scope:

~~~js
console.log(double(4)); // 8

function double(number) {
    return number * 2;
}
~~~

This works because the function declaration is available throughout its scope.

## var declarations

A var declaration is hoisted and initialized with undefined. Its assignment still happens where the assignment appears:

~~~js
console.log(label); // undefined
var label = "ready";
console.log(label); // ready
~~~

The code behaves conceptually like a declaration near the top followed by the assignment at its original line. This can make accidental early reads harder to notice.

## let and const temporal dead zone

let and const declarations are also processed for their scope, but cannot be accessed before their declaration is initialized:

~~~js
// console.log(count); // ReferenceError
let count = 3;
console.log(count); // 3
~~~

The time between entering the scope and reaching the declaration is called the temporal dead zone. Keeping declarations before their first use avoids this error.

## Function expressions follow variable rules

A function expression is assigned to a variable, so its availability follows that variable declaration:

~~~js
const greet = function () {
    return "Hello";
};

console.log(greet()); // Hello
~~~

Calling greet before this const declaration would cause a ReferenceError.

## Class declarations

Class declarations also cannot be used before their declaration:

~~~js
class Badge {
    constructor(label) {
        this.label = label;
    }
}

console.log(new Badge("New").label); // New
~~~

## Common mistakes

- Hoisting does not move source code text; it describes how declarations are handled.
- var can be read early as undefined, which may hide a bug.
- let and const cannot be accessed before initialization.
- Function declarations and function expressions have different early-use behavior.

## Exercises with solutions

### Exercise 1

What does the first log print? It prints undefined.

~~~js
console.log(score); // undefined
var score = 10;
~~~

### Exercise 2

Why does this call work? The function declaration is available in its scope.

~~~js
console.log(makeTag("news")); // [news]
function makeTag(word) {
    return "[" + word + "]";
}
~~~

### Exercise 3

Would the first log work with let? No. It throws a ReferenceError because the declaration has not initialized.

~~~js
// console.log(theme);
let theme = "light";
~~~

## Coding challenge - Predict declaration behavior

Explain or run each case. The function declaration works before its line; var is undefined before assignment; const must be initialized before reading.

~~~js
console.log(formatName("ari")); // Ari
function formatName(name) {
    return name[0].toUpperCase() + name.slice(1);
}

console.log(quantity); // undefined
var quantity = 2;

const ready = true;
console.log(ready); // true
~~~

## Key takeaways

- Function declarations are available throughout their scope.
- var is initialized as undefined before its assignment runs.
- let and const cannot be accessed before initialization.
- Declare variables before using them for straightforward, predictable code.

| Previous | Next |
| --- | --- |
| [Use Code Blocks and Block Scope](057-use-code-blocks-and-block-scope.md) | [Choose Between var, let, and const](059-choose-between-var-let-and-const.md) |
## References

- [Hoisting](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)
