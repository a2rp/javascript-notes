# Chapter 121 - Use an Asynchronous Debugging Checklist

| Previous | Next |
| --- | --- |
| [Debug Asynchronous JavaScript](120-debug-asynchronous-javascript.md) | [Choose Clear JavaScript Naming Conventions](122-choose-clear-javascript-naming-conventions.md) |

The browser console has tools for inspecting values, organizing output, measuring time, and tracing how code was reached. Choose a method that answers a specific debugging question, then remove temporary instrumentation when it is no longer useful.

## Useful console methods

- `console.log(value)` displays general information.
- `console.info(value)` labels informational output.
- `console.warn(value)` marks a warning.
- `console.error(value)` marks a failure message.
- `console.table(rows)` displays tabular data.
- `console.dir(value)` displays an object's properties as a hierarchy in supporting consoles.
- `console.assert(condition, message)` reports when the condition is false.
- `console.count(label)` counts how often a point is reached.
- `console.group(label)` and `console.groupEnd()` organize related output.
- `console.time(label)` and `console.timeEnd(label)` measure elapsed time for a labeled operation.
- `console.trace(label)` prints the current call stack in supporting consoles.

Console output and exact formatting can vary by browser. These methods help developers inspect behavior; they are not a substitute for handling failures in the application.

## Example: inspect a collection

~~~js
const tasks = [
    { title: "Outline", done: true },
    { title: "Draft", done: false },
];

console.table(tasks);
console.assert(tasks.length > 0, "Expected at least one task");
~~~

## Example: measure a small operation

~~~js
console.time("sum");
const total = [2, 4, 6, 8].reduce((sum, value) => sum + value, 0);
console.timeEnd("sum");
console.log({ total });
~~~

For serious performance comparisons, use repeatable measurements and browser performance tools. A single console timer is only a quick observation.

## Debugging checklist

1. Reproduce the issue with the same inputs.
2. Read the console error and inspect its line.
3. Log the values and types at the point where behavior changes.
4. Set a breakpoint if the sequence is hard to follow.
5. Check network responses for asynchronous work.
6. Change one thing and repeat the same reproduction steps.

## Exercises with answers

1. **Which method is suited to an array of records?**

   `console.table()`.

2. **How can you find how many times a line is reached?**

   Use `console.count()` with a descriptive label.

3. **Can one `console.time()` measurement prove a performance improvement?**

   No. It is a quick measurement. Reliable performance comparisons need repeated, controlled runs and appropriate profiling tools.

### Coding challenge with solution

Instrument a function to count its calls, display each record, and time processing. Return the total value.

~~~js
function sumRecords(records) {
    console.count("sumRecords calls");
    console.time("sumRecords duration");
    console.table(records);

    const total = records.reduce((sum, record) => sum + record.value, 0);
    console.timeEnd("sumRecords duration");
    return total;
}

console.log(sumRecords([{ value: 3 }, { value: 7 }])); // 10
~~~

| Previous | Next |
| --- | --- |
| [Debug Asynchronous JavaScript](120-debug-asynchronous-javascript.md) | [Choose Clear JavaScript Naming Conventions](122-choose-clear-javascript-naming-conventions.md) |
## References

- [Debugging JavaScript](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Debugging_JavaScript)
