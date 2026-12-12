| [Previous: Set a Function Receiver with call](204-set-a-function-receiver-with-call.md) | [Next: Create a Bound Function with bind](206-create-a-bound-function-with-bind.md) |
| --- | ---: |

# 205 - Set a Function Receiver with apply

**Course section:** Advanced functions  
**Prerequisites:** Chapters 203 and 204.  
**Core idea:** `apply()` invokes a regular function with a chosen `this` value and supplies its arguments from an array-like value.

## Supply arguments as a list

~~~js
function describeTask(action, place) {
    return `${this.person} will ${action} at ${place}`;
}

const context = { person: "Lee" };
const details = ["review code", "the studio"];

console.log(describeTask.apply(context, details));
~~~

The first argument sets `this`; the second contains the function arguments.

## Compare call and apply

~~~js
function addThree(first, second, third) {
    return first + second + third;
}

addThree.call(null, 2, 4, 6);
addThree.apply(null, [2, 4, 6]);
~~~

Choose `call` when values are already separate. Choose `apply` when they are already collected in an array-like value. Modern spread syntax is often simpler:

~~~js
const values = [2, 4, 6];
Math.max(...values);
~~~

## Keep receiver behavior predictable

Like `call`, `apply` has `this` conversion rules affected by strict mode. Use a real object when the function expects a receiver, and do not depend on global-object substitution.

## Solved review

1. **What does the second argument to `apply` represent?** An array or array-like collection of arguments.
2. **Can `apply` pass a receiver?** Yes, its first argument is the receiver value.
3. **What is a modern alternative when arguments are in an array?** Spread syntax, such as `fn(...values)`.

## Solved exercise

Use an array of numbers to find the largest value:

~~~js
const scores = [61, 88, 74];
console.log(Math.max.apply(null, scores));
~~~

The result is `88`.

## Solved coding challenge

Create a reusable sentence function and pass a list of details:

~~~js
function taskSummary(verb, item, deadline) {
    return `${this.name} will ${verb} ${item} by ${deadline}`;
}

const editor = { name: "Sam" };
const task = ["review", "the draft", "Friday"];
console.log(taskSummary.apply(editor, task));
~~~

The result is `Sam will review the draft by Friday`.


| [Previous: Set a Function Receiver with call](204-set-a-function-receiver-with-call.md) | [Next: Create a Bound Function with bind](206-create-a-bound-function-with-bind.md) |
| --- | ---: |
## References

- [Function.prototype.apply()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)
