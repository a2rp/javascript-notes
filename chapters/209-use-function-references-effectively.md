| [Previous: Keep Private State with Closures](208-keep-private-state-with-closures.md) | [Next: Check Your Advanced Function Skills](210-check-your-advanced-function-skills.md) |
| --- | ---: |

# 209 - Use Function References Effectively

**Course section:** Advanced functions  
**Prerequisites:** Chapters 040 to 048 and 200 to 208.  
**Core idea:** A function reference is a value that can be stored, passed, or invoked. Built-in functions and methods also follow this pattern.

## Reference versus result

~~~js
function getStatus() {
    return "ready";
}

const operation = getStatus;
const result = getStatus();

console.log(typeof operation);
console.log(result);
~~~

`operation` is a function. `result` is the string returned by calling it.

## Functions as properties

~~~js
const tools = {
    uppercase(text) {
        return text.toUpperCase();
    },
};

const convert = tools.uppercase;
console.log(convert.call(tools, "notes"));
~~~

When extracting a method that uses `this`, preserve its receiver with `call`, `bind`, or a wrapper function.

## Built-in function examples

~~~js
const labels = ["functions", "objects"];
const upperLabels = labels.map((label) => label.toUpperCase());
const rounded = Math.round(4.6);
const parsed = Number.parseInt("42px", 10);
~~~

Read API documentation to learn accepted arguments, return values, errors, and side effects. Do not assume two similarly named methods behave the same.

## Solved review

1. **What does `typeof operation` return?** `"function"`.
2. **How do you call a function reference?** Add parentheses and any arguments, such as `operation()`.
3. **What should you check before using a built-in method?** Its inputs, output, behavior, and whether it mutates data.

## Solved exercise

Store a function reference and call it later:

~~~js
const square = (number) => number * number;
const calculation = square;
console.log(calculation(6));
~~~

The result is `36`.

## Solved coding challenge

Create a small registry of operations and run a selected one:

~~~js
const operations = {
    double: (value) => value * 2,
    negate: (value) => -value,
};

function runOperation(name, value) {
    return operations[name](value);
}

console.log(runOperation("double", 9));
~~~

The result is `18`.


| [Previous: Keep Private State with Closures](208-keep-private-state-with-closures.md) | [Next: Check Your Advanced Function Skills](210-check-your-advanced-function-skills.md) |
| --- | ---: |
## References

- [Function object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)
