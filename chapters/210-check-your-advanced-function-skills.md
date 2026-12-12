| [Previous: Use Function References Effectively](209-use-function-references-effectively.md) | [Next: Explore the JavaScript Object Learning Path](211-explore-the-javascript-object-learning-path.md) |
| --- | ---: |

# 210 - Check Your Advanced Function Skills

**Course section:** Advanced functions  
**Prerequisites:** Chapters 200 to 209.  
**Core idea:** Use this solved quiz to check whether you can select and explain common function patterns.

## Solved quiz

### 1. Which expression passes a callback without calling it?

~~~js
setTimeout(showMessage, 100);
~~~

**Answer:** `showMessage`. The timer calls the function later. `showMessage()` would call it immediately.

### 2. What does `bind` return?

**Answer:** A new function configured with a receiver and optional leading arguments. It does not invoke the original function immediately.

### 3. What is the output?

~~~js
function makeValue(value) {
    return () => value + 1;
}

const next = makeValue(8);
console.log(next());
~~~

**Answer:** `9`. The returned function closes over `value`.

### 4. Which function form inherits surrounding `this`?

**Answer:** An arrow function. A regular function determines `this` from its call form.

### 5. What is the difference between `call` and `apply`?

**Answer:** Both invoke immediately with a selected receiver. `call` takes arguments separately; `apply` takes them from a list.

### 6. Why might an IIFE be less necessary in a module?

**Answer:** Modules already have their own scope for top-level declarations.

## Solved exercise

Fix the following so the callback receives the value `4`:

~~~js
function report(value) {
    console.log(`Value: ${value}`);
}

function later(callback, value) {
    callback(value);
}

later(report, 4);
~~~

It prints `Value: 4`. Pass the function and the value separately.

## Solved coding challenge

Create a function factory that keeps a label and returns a callback for formatting numbers:

~~~js
function makeNumberLabel(label) {
    return (number) => `${label}: ${number}`;
}

const showAttempts = makeNumberLabel("Attempts");
console.log([1, 2, 3].map(showAttempts));
~~~

The result is `["Attempts: 1", "Attempts: 2", "Attempts: 3"]`.


| [Previous: Use Function References Effectively](209-use-function-references-effectively.md) | [Next: Explore the JavaScript Object Learning Path](211-explore-the-javascript-object-learning-path.md) |
| --- | ---: |
## References

- [Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
