# Chapter 057 - Use Code Blocks and Block Scope

| Previous | Next |
| --- | --- |
| [Understand JavaScript Scope](056-understand-javascript-scope.md) | [Understand JavaScript Hoisting](058-understand-javascript-hoisting.md) |

A block is a group of statements between curly braces. Blocks appear in conditionals, loops, and standalone sections. With let and const, a block also creates a scope.

## A block in a conditional

~~~js
const isReady = true;

if (isReady) {
    const message = "Start";
    console.log(message); // Start
}

// message is not available here
~~~

The variable is available inside the braces where it was declared. A block can keep temporary details close to the logic that uses them.

## A block in a loop

~~~js
for (let index = 0; index < 3; index += 1) {
    const label = "Item " + index;
    console.log(label);
}

// index and label are not available here
~~~

Each loop iteration can have its own block-scoped bindings. This makes let and const useful for predictable loop variables.

## Standalone blocks

A block can be written on its own to create a small scope:

~~~js
const value = "outside";

{
    const value = "inside";
    console.log(value); // inside
}

console.log(value); // outside
~~~

Standalone blocks are less common than function, loop, and conditional blocks, but they demonstrate the scope rule clearly.

## var behaves differently

var is function-scoped rather than block-scoped:

~~~js
if (true) {
    var oldStyle = "visible after the block";
}

console.log(oldStyle); // visible after the block
~~~

This behavior can surprise readers. Prefer let or const for block-scoped variables in modern JavaScript. A later chapter compares these declarations in detail.

## Blocks do not create object copies

Block scope controls variable names. It does not clone an object:

~~~js
const settings = { volume: 2 };

{
    settings.volume = 4;
}

console.log(settings.volume); // 4
~~~

The block can access and mutate an outer object when the object variable is in scope.

## Common mistakes

- A variable declared with let or const inside a block cannot be read outside it.
- Curly braces in an object literal do not create a block scope.
- var can escape a conditional or loop block because it is not block-scoped.
- Block scope hides a name, but it does not prevent side effects on shared objects.

## Exercises with solutions

### Exercise 1

Which output is visible after the conditional? The inner log says open; the final log says closed.

~~~js
const door = "closed";
if (true) {
    const door = "open";
    console.log(door); // open
}
console.log(door); // closed
~~~

### Exercise 2

Can the loop variable be read after the loop? No, because let is scoped to the loop.

~~~js
for (let step = 1; step <= 2; step += 1) {
    console.log(step); // 1, then 2
}
// step is not defined here
~~~

### Exercise 3

Predict what happens when reading var after the block.

~~~js
{
    var result = "available";
}
console.log(result); // available
~~~

## Coding challenge - Keep a temporary calculation local

Calculate a subtotal inside a block and expose only the final message:

~~~js
const itemCount = 3;
let message;

{
    const price = 12;
    const subtotal = itemCount * price;
    message = "Subtotal: " + subtotal;
}

console.log(message); // Subtotal: 36
// price and subtotal stay inside the block
~~~

## Key takeaways

- Curly-brace blocks group statements.
- let and const declarations belong to their nearest block.
- var declarations are not limited to ordinary block scope.
- Use blocks to keep temporary variables local and readable.

| Previous | Next |
| --- | --- |
| [Understand JavaScript Scope](056-understand-javascript-scope.md) | [Understand JavaScript Hoisting](058-understand-javascript-hoisting.md) |
## References

- [Block statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/block)
