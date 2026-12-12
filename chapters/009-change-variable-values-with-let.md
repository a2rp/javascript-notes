| [Previous: Store Values with JavaScript Variables](008-store-values-with-javascript-variables.md) | [Next: Keep Bindings Fixed with const](010-keep-bindings-fixed-with-const.md) |
| --- | ---: |

# 009 - Change Variable Values with let

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 008. You should know how to declare a variable and assign a value.  
**Core idea:** `let` declares a variable that can be reassigned, and keeps that variable inside the block where it is declared.

## Declare a value that can change

Use `let` when a variable needs a different value later in the program.

~~~js
let currentScore = 0;
console.log(currentScore);

currentScore = 10;
console.log(currentScore);
~~~

The first log shows `0`. The assignment changes `currentScore`, so the second log shows `10`.

You can initialize a `let` variable when you declare it:

~~~js
let currentPage = 1;
currentPage = currentPage + 1;

console.log(currentPage);
~~~

The result is `2`. The program reads the old value, calculates a new value, and assigns it back to the same variable.

## Declare first, assign later

You can declare a `let` variable without giving it a value immediately. Before its first assignment, its value is `undefined`.

~~~js
let selectedTopic;
console.log(selectedTopic);

selectedTopic = "variables";
console.log(selectedTopic);
~~~

Initialize a variable at declaration when you already know its starting value. Declaring first can be useful when a value will only be available later in the flow of a program.

## Reassign without writing let again

The declaration keyword is needed once in a scope. Later assignments use the name and equals sign without repeating `let`.

~~~js
let status = "Waiting";
status = "Ready";
status = "Complete";

console.log(status);
~~~

The final value is `"Complete"`.

Writing `let` again in the same scope is a redeclaration, not a normal reassignment:

~~~js
let status = "Waiting";
let status = "Ready";
~~~

Do not run this example. JavaScript reports an error because `status` is declared twice in the same scope. To update it, write `status = "Ready";`.

## Understand a block

A block is a group of statements surrounded by curly braces. Blocks appear in structures such as `if` statements, loops, and functions.

~~~js
{
    let message = "This value is inside the block.";
    console.log(message);
}
~~~

The braces mark where the block begins and ends. A `let` variable declared inside the block is available within that block.

~~~js
{
    let message = "Inside the block";
    console.log(message);
}

console.log(message);
~~~

The final console statement causes an error because `message` does not exist outside the block where it was declared.

## Use separate blocks for separate values

Two blocks can each declare a `let` variable with the same name. These are separate variables with separate block scope.

~~~js
{
    let label = "First card";
    console.log(label);
}

{
    let label = "Second card";
    console.log(label);
}
~~~

Each block has its own `label`. This can be useful when separate sections need temporary values, but choose clear names so the code remains easy to understand.

## Compare let with var inside a block

`var` is scoped to a function rather than to a block. This means a `var` declared inside braces can still be available after those braces.

~~~js
{
    var oldStyleLabel = "Declared in a block";
}

console.log(oldStyleLabel);
~~~

This works because `var` does not use block scope. By contrast, a `let` declaration inside a block is limited to that block.

~~~js
{
    let modernLabel = "Declared in a block";
}

console.log(modernLabel);
~~~

The last line causes an error because `modernLabel` is outside its scope. Prefer `let` or `const` in modern code and avoid relying on `var` behavior.

At the top level of a browser script, `var` and `let` also differ in how they interact with the global environment. That detail is not needed for everyday beginner examples. The important rule here is that `let` stays within its block.

## A block can control when a value is available

An `if` statement creates a block. A variable declared with `let` inside the block is only available while writing statements inside that block.

~~~js
const hasBook = true;

if (hasBook) {
    let readingMessage = "Start reading.";
    console.log(readingMessage);
}
~~~

The console call is inside the same block as `readingMessage`, so it can access that variable. Conditions receive a full explanation in a later chapter.

## Declare before using the variable

With `let`, declare a variable before trying to read it. The area from the start of its scope until its declaration is known as the temporal dead zone. During that period, trying to use the variable causes an error.

~~~js
console.log(nextLesson);
let nextLesson = "Variables";
~~~

Do not run this example as a working program. It fails because `nextLesson` is read before its declaration. Move the declaration above the console call:

~~~js
let nextLesson = "Variables";
console.log(nextLesson);
~~~

This rule makes it clearer which values are available at each point in the program.

## let and var have different redeclaration rules

JavaScript allows a `var` declaration to be repeated in the same scope, which can hide accidental naming mistakes.

~~~js
var topic = "HTML";
var topic = "JavaScript";

console.log(topic);
~~~

The second declaration replaces the first value. A repeated `let` declaration in the same scope is an error, which helps catch mistakes earlier.

~~~js
let topic = "HTML";
topic = "JavaScript";

console.log(topic);
~~~

This is the correct way to update the value: declare once with `let`, then assign a new value without the keyword.

## Use let when the value represents changing state

Some values naturally change as a program runs. A count, selected page, current score, or status may need reassignment.

~~~js
let completedTasks = 0;
completedTasks = completedTasks + 1;
completedTasks = completedTasks + 1;

console.log(`Completed tasks: ${completedTasks}`);
~~~

Use a clear name that describes the current value. If the value should never be reassigned, `const` is a better choice. The next chapter looks closely at `const`.

## Practice checks

1. Declare a score with `let`, assign it a new value, and log both values.
2. Declare a variable without an initial value and inspect it before assignment.
3. Explain why a later assignment does not repeat the `let` keyword.
4. Find a repeated declaration in the same scope and rewrite it as reassignment.
5. Draw the start and end of a block around a `let` declaration.
6. Predict whether a variable inside a block is available after the closing brace.
7. Compare a `let` declared inside braces with a `var` declared there.
8. Explain why an undeclared variable read before its `let` declaration fails.
9. Move a declaration above the first statement that uses it.
10. Create two blocks that each declare a variable named `message`.
11. Decide which values in a sample program should use `let` because they change.
12. Replace a `var` counter with `let` and check the scope.
13. Explain what the temporal dead zone describes.
14. Choose between `let` and `const` for a value that changes and one that stays fixed.

## Exercises

1. Create a counter that begins at zero and increases by one three times.
2. Create a `let` variable for a selected page and update it after a user moves forward.
3. Declare a status variable, then change it from `"Waiting"` to `"Ready"`.
4. Declare a value inside a block and use it inside that block.
5. Move a console call outside its block, observe the error, and then fix it.
6. Write two blocks that each declare their own `let` variable with the same name.
7. Change a repeated `let` declaration into a proper assignment.
8. Compare `var` and `let` inside a block by predicting whether each name can be read afterward.
9. Move a `let` declaration above the first statement that needs its value.
10. Replace an old `var` counter with `let`.
11. Review a small program and mark the scope of every `let` variable.
12. Explain why a constant title should not use `let` if it will never change.

## Coding challenges

### Challenge 1 - Page counter

Create a current page variable that starts at 1. Increase it twice, display the page after each change, and keep the variable inside a block used for the reading session.

### Challenge 2 - Two local labels

Create two separate blocks for two profile cards. Declare a `let` variable named `label` inside each block with a different value. Display each label inside its own block, then explain why neither variable is available outside its braces.

### Challenge 3 - Repair the progress script

Start with a script that reads a `let` variable before declaring it, redeclares the same variable, and tries to access a block-scoped value outside its block. Fix each issue and explain the scope or declaration rule involved.

## Quick review

- `let` declares a variable that can be reassigned.
- Declare a `let` variable once in a scope, then assign new values without repeating `let`.
- A `let` variable is available only inside the block where it is declared.
- Read a `let` variable only after its declaration.
- Prefer `let` or `const` over `var` in modern beginner code.

| [Previous: Store Values with JavaScript Variables](008-store-values-with-javascript-variables.md) | [Next: Keep Bindings Fixed with const](010-keep-bindings-fixed-with-const.md) |
| --- | ---: |
## References

- [let declaration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let)
