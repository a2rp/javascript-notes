| [Previous: Avoid Common Asynchronous Mistakes](231-avoid-common-asynchronous-mistakes.md) | [Next: Cancel Requests with AbortController](233-cancel-requests-with-abortcontroller.md) |
| --- | ---: |

# 232 - Debug Asynchronous JavaScript

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 088 to 096, 116 to 121, and 223 to 231.  
**Core idea:** Debug asynchronous code by tracing when each operation starts, settles, and continues, while attaching error handling to the returned Promise.

## Log the sequence with labels

~~~js
console.log("1 - start");

Promise.resolve()
    .then(() => console.log("3 - promise reaction"))
    .catch((error) => console.error("promise error", error));

setTimeout(() => console.log("4 - timer callback"), 0);
console.log("2 - synchronous end");
~~~

Labels make the observed order easier to compare with the expected flow.

## Return and inspect Promises

~~~js
async function loadValue() {
    const response = await fetch("/api/value");
    console.log("status", response.status);
    return response.json();
}

loadValue()
    .then((value) => console.log("value", value))
    .catch((error) => console.error("load failed", error));
~~~

Log useful checkpoints and attach a rejection handler at the call site. Inspect the network request and response in browser developer tools when debugging `fetch`.

## Use breakpoints across awaits

Place a breakpoint before the asynchronous call, after the `await`, and in `catch`. Inspect local values at each point. The function resumes later, so its continuation is not the same uninterrupted call stack.

## Common debugging checklist

1. Did the async function call return a Promise?
2. Was the Promise awaited or returned?
3. Did the API reject, or did it fulfill with an unsuccessful HTTP response?
4. Is there a `.catch` or `try...catch` for this path?
5. Is a loop intentionally sequential or concurrent?
6. Does a timer delay reflect a minimum delay rather than an exact time?

## Solved review

1. **Where should you log a value returned from async work?** In a continuation after `await` or in a `.then` callback.
2. **Does `fetch` reject for every unsuccessful HTTP status?** No. Check the Response status.
3. **What should be inspected for a browser request?** Request details, status, response body, and console errors.

## Solved exercise

Add a rejection handler so a failed promise does not become unhandled:

~~~js
Promise.reject(new Error("Missing data"))
    .catch((error) => console.log(error.message));
~~~

It prints `Missing data`.

## Solved coding challenge

Build an async function that logs a start and completion marker and reports a failure clearly:

~~~js
async function inspectTask(task) {
    console.log("start", task.id);
    try {
        const result = await task.run();
        console.log("complete", task.id, result);
        return result;
    } catch (error) {
        console.error("failed", task.id, error.message);
        throw error;
    }
}
~~~

The function preserves the original rejection after logging enough context for diagnosis.

| [Previous: Avoid Common Asynchronous Mistakes](231-avoid-common-asynchronous-mistakes.md) | [Next: Cancel Requests with AbortController](233-cancel-requests-with-abortcontroller.md) |
| --- | ---: |
## References

- [Debug asynchronous JavaScript](https://developer.chrome.com/docs/devtools/javascript/)
