| [Previous: Represent Completion with Promises](226-represent-completion-with-promises.md) | [Next: Run Independent Tasks in Parallel](228-run-independent-tasks-in-parallel.md) |
| --- | ---: |

# 227 - Write Promise-Based Functions with async

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 088 to 092 and 226.  
**Core idea:** An `async` function always returns a Promise. `await` pauses that function until a Promise settles, without blocking the JavaScript thread.

## An async function returns a Promise

~~~js
async function getGreeting() {
    return "Hello";
}

getGreeting().then(console.log);
~~~

Returning a normal value fulfills the returned Promise with that value. Throwing an error rejects it.

## Await a Promise

~~~js
function wait(milliseconds) {
    return new Promise((resolve) => setTimeout(resolve, milliseconds));
}

async function showSteps() {
    console.log("Start");
    await wait(20);
    console.log("Continue");
}

showSteps();
~~~

Only the `showSteps` function pauses at `await`. Other code can continue running.

## Handle errors with try and catch

~~~js
async function loadRecord() {
    try {
        const record = await Promise.reject(new Error("Unavailable"));
        return record;
    } catch (error) {
        return `Could not load: ${error.message}`;
    }
}

loadRecord().then(console.log);
~~~

Use `try` and `catch` for local error handling, or allow the returned Promise to reject for a caller to handle.

## Await in a loop

~~~js
async function processInOrder(values, process) {
    const results = [];
    for (const value of values) {
        results.push(await process(value));
    }
    return results;
}
~~~

This runs one operation at a time. If operations are independent, `Promise.all` may be faster.

## Solved review

1. **What does an async function return?** A Promise.
2. **Does `await` block the whole browser thread?** No, it suspends only the async function's continuation.
3. **How does a thrown error inside an async function appear to its caller?** As a rejected Promise.

## Solved exercise

Write an async function that returns twice a value:

~~~js
async function doubleLater(value) {
    return value * 2;
}

doubleLater(9).then(console.log);
~~~

It fulfills with `18`.

## Solved coding challenge

Await a delayed value, catch a rejection, and always print a completion message:

~~~js
async function readStatus() {
    try {
        return await Promise.resolve("Ready");
    } catch (error) {
        return error.message;
    } finally {
        console.log("Status check finished");
    }
}

readStatus().then(console.log);
~~~

It first prints `Status check finished`, then `Ready`.

| [Previous: Represent Completion with Promises](226-represent-completion-with-promises.md) | [Next: Run Independent Tasks in Parallel](228-run-independent-tasks-in-parallel.md) |
| --- | ---: |
## References

- [async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
