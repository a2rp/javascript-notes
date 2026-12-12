# Chapter 059 - Choose Between var, let, and const

| Previous | Next |
| --- | --- |
| [Understand JavaScript Hoisting](058-understand-javascript-hoisting.md) | [Use JavaScript Strict Mode](060-use-javascript-strict-mode.md) |

JavaScript has three common variable declaration keywords. They differ in reassignment, scope, and how early access behaves. Modern code usually starts with const, uses let when reassignment is needed, and avoids var in new code.

## const for bindings that are not reassigned

~~~js
const course = "JavaScript";
console.log(course); // JavaScript
~~~

Reassigning a const binding is an error:

~~~js
const limit = 5;
// limit = 6; // TypeError
~~~

const does not make an object immutable. It prevents assigning a different value to the variable:

~~~js
const learner = { name: "Ari" };
learner.name = "Mina";
console.log(learner.name); // Mina
~~~

## let when the binding changes

~~~js
let attempts = 0;
attempts += 1;
attempts += 1;

console.log(attempts); // 2
~~~

Use let for values that need reassignment, such as a counter or a result that is filled in later.

## var and function scope

var allows reassignment and is scoped to a function rather than a block:

~~~js
function showVar() {
    if (true) {
        var note = "inside";
    }
    console.log(note); // inside
}
showVar();
~~~

This can create surprising behavior in loops and conditionals. Prefer let or const for block scope.

## Compare scope and reassignment

~~~js
if (true) {
    const fixed = "inside";
    let changing = 1;
    var shared = "visible outside block";
}

console.log(shared); // visible outside block
// fixed and changing are not available here
~~~

let and const cannot be redeclared in the same scope. var has different redeclaration behavior, another reason it can hide mistakes.

## A practical choice

~~~js
const userName = "Sam";
let score = 0;
score += 10;

console.log(userName, score);
~~~

The object or array assigned to const can still be changed:

~~~js
const colors = ["black", "white"];
colors.push("gray");
console.log(colors); // ["black", "white", "gray"]
~~~

## Common mistakes

- const prevents reassignment, not changes to an object or array's contents.
- Use let only when the binding needs a new value.
- var is function-scoped and can escape blocks.
- Do not select const merely because the data is conceptually fixed if the binding must be reassigned, and do not select let without a reason to reassign.

## Exercises with solutions

### Exercise 1

Which declaration fits a running score? let, because it changes.

~~~js
let score = 0;
score += 1;
console.log(score); // 1
~~~

### Exercise 2

Which declaration fits a fixed site title? const.

~~~js
const siteTitle = "Study Space";
console.log(siteTitle);
~~~

### Exercise 3

Can an array declared with const accept another item? Yes, because the array binding is unchanged.

~~~js
const tasks = ["read"];
tasks.push("practice");
console.log(tasks.length); // 2
~~~

## Coding challenge - Select declarations

Choose const for the username, let for the changing total, and const for the array binding. The solution follows:

~~~js
const username = "Mina";
let total = 0;
const points = [3, 4, 5];

for (const point of points) {
    total += point;
}

console.log(username); // Mina
console.log(total); // 12
~~~

## Key takeaways

- Prefer const when a variable binding will not be reassigned.
- Use let when a new value must be assigned later.
- Avoid var in modern code because its function scope and redeclaration behavior are less predictable.
- const objects and arrays can still have their contents changed.

| Previous | Next |
| --- | --- |
| [Understand JavaScript Hoisting](058-understand-javascript-hoisting.md) | [Use JavaScript Strict Mode](060-use-javascript-strict-mode.md) |
## References

- [var, let, and const](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#declarations)
