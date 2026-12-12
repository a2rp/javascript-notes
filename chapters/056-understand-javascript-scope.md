# Chapter 056 - Understand JavaScript Scope

| Previous | Next |
| --- | --- |
| [Create Objects with Constructors](055-create-objects-with-constructors.md) | [Use Code Blocks and Block Scope](057-use-code-blocks-and-block-scope.md) |

Scope determines where a variable can be accessed. Understanding scope helps prevent accidental name conflicts and keeps data available only where it is needed.

## Global scope

A variable declared outside functions and blocks is available to code in its surrounding script or module:

~~~js
const courseName = "JavaScript";

function showCourse() {
    console.log(courseName);
}

showCourse(); // JavaScript
~~~

Avoid putting every variable in global scope. Global names are easy to collide with and make behavior harder to track.

## Function scope

Variables declared inside a function are available inside that function and its nested scopes, but not outside:

~~~js
function createLabel() {
    const label = "New";
    return label;
}

console.log(createLabel()); // New
// console.log(label); // ReferenceError: label is not defined
~~~

Each function call creates its own local scope:

~~~js
function makeMessage(name) {
    const message = "Hello, " + name;
    return message;
}

console.log(makeMessage("Ari")); // Hello, Ari
console.log(makeMessage("Mina")); // Hello, Mina
~~~

## Lexical scope and nested functions

A nested function can read variables from the surrounding function where it was defined:

~~~js
function makeCounter() {
    let count = 0;

    function increase() {
        count += 1;
        return count;
    }

    return increase;
}

const countUp = makeCounter();
console.log(countUp()); // 1
console.log(countUp()); // 2
~~~

The inner function can still access count after makeCounter finishes. This behavior is called a closure. The function keeps access to the lexical environment where it was created.

## Shadowing a name

A nested scope can declare a local variable with the same name as an outer variable. The inner declaration shadows the outer one in its scope:

~~~js
const status = "global";

function showStatus() {
    const status = "local";
    console.log(status); // local
}

showStatus();
console.log(status); // global
~~~

Shadowing is legal but can make code harder to follow. Use distinct names when the values have different meanings.

## Scope lookup

When JavaScript reads a variable name, it looks in the current scope, then enclosing scopes, continuing outward:

~~~js
const color = "silver";

function makePanel() {
    const width = 300;

    function describe() {
        return color + " panel, " + width + "px";
    }

    return describe();
}

console.log(makePanel()); // silver panel, 300px
~~~

## Common mistakes

- A local variable cannot be used before its scope is entered or outside that scope.
- Function parameters are local names within the function.
- A nested function can read outer variables, but outer code cannot directly read the nested function's local variables.
- Minimize global state so independent parts of a program do not accidentally affect each other.

## Exercises with solutions

### Exercise 1

Can outside code read secret? No. It is local to the function.

~~~js
function reveal() {
    const secret = "local";
    return secret;
}

console.log(reveal()); // local
~~~

### Exercise 2

What does the inner log print? It prints inside because the inner declaration shadows the outer name.

~~~js
const mode = "outside";
function showMode() {
    const mode = "inside";
    console.log(mode); // inside
}
showMode();
console.log(mode); // outside
~~~

### Exercise 3

Complete the closure so each call returns the next number.

~~~js
function makeSequence() {
    let next = 1;
    return function () {
        return next++;
    };
}

const sequence = makeSequence();
console.log(sequence()); // 1
console.log(sequence()); // 2
~~~

## Coding challenge - Create a private score tracker

Keep the score variable inside a function and return a method that updates and reads it:

~~~js
function makeScoreTracker() {
    let score = 0;

    return {
        add(points) {
            score += points;
            return score;
        },
        read() {
            return score;
        },
    };
}

const tracker = makeScoreTracker();
tracker.add(5);
tracker.add(3);
console.log(tracker.read()); // 8
~~~

## Key takeaways

- Scope controls where a variable name is visible.
- Function-local variables stay inside their function.
- Nested functions can access enclosing lexical scopes.
- A closure retains access to variables from the scope where the function was created.

| Previous | Next |
| --- | --- |
| [Create Objects with Constructors](055-create-objects-with-constructors.md) | [Use Code Blocks and Block Scope](057-use-code-blocks-and-block-scope.md) |
## References

- [Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
