# Chapter 073 - Use const with JavaScript Arrays

| Previous | Next |
| --- | --- |
| [Review JavaScript Array Methods](072-review-javascript-array-methods.md) | [Store Unique Values in JavaScript Sets](074-store-unique-values-in-javascript-sets.md) |

const prevents reassignment of a variable binding. It does not freeze an array. You can still add, remove, or replace array items while the variable continues to refer to the same array.

## Change items in a const array

~~~js
const colors = ["black", "white"];
colors[0] = "gray";
colors.push("blue");

console.log(colors); // ["gray", "white", "blue"]
~~~

## Reassignment is not allowed

~~~js
const topics = ["functions"];
// topics = ["arrays"]; // TypeError
~~~

Use let if the variable itself must point to another array:

~~~js
let selected = ["functions"];
selected = ["arrays"];
console.log(selected); // ["arrays"]
~~~

## Keep a constant array unchanged with copying

~~~js
const base = ["a", "b"];
const extended = [...base, "c"];

console.log(base); // ["a", "b"]
console.log(extended); // ["a", "b", "c"]
~~~

Spreading makes a shallow copy. Nested objects within the array are still shared references unless copied separately.

## Freeze is shallow

Object.freeze can stop direct changes to an array's own items:

~~~js
const fixed = Object.freeze(["north", "south"]);
// fixed.push("east"); // TypeError in strict mode
~~~

Freezing is shallow, so nested objects can still be changed unless they are frozen too. Prefer clear data flow and copies where practical.

## Exercises with solutions

### Exercise 1

Can an item be added to an array declared with const? Yes.

~~~js
const steps = ["plan"];
steps.push("build");
console.log(steps); // ["plan", "build"]
~~~

### Exercise 2

Create a new list with "review" without changing the original.

~~~js
const tasks = ["plan", "build"];
const revised = [...tasks, "review"];
console.log(tasks); // ["plan", "build"]
console.log(revised); // ["plan", "build", "review"]
~~~

## Coding challenge - Preserve a default menu

Create a customized menu while keeping the source list as-is:

~~~js
const defaultMenu = ["Home", "Lessons"];
const userMenu = [...defaultMenu, "Practice"];

console.log(defaultMenu); // ["Home", "Lessons"]
console.log(userMenu); // ["Home", "Lessons", "Practice"]
~~~

## Key takeaways

- const protects the binding, not the array contents.
- Mutating a const array is allowed.
- Reassigning a const variable is not allowed.
- Use copies when a new array is needed without changing the original.

| Previous | Next |
| --- | --- |
| [Review JavaScript Array Methods](072-review-javascript-array-methods.md) | [Store Unique Values in JavaScript Sets](074-store-unique-values-in-javascript-sets.md) |
## References

- [const declaration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const)
