| [Previous: Use Static Class Methods](222-use-static-class-methods.md) | [Next: Run Work Without Blocking the Page](224-run-work-without-blocking-the-page.md) |
| --- | ---: |

# 223 - Learn the Asynchronous JavaScript Path

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 088 to 096, 146 to 152, and 164. You should recognize promises, events, and browser requests.  
**Core idea:** Asynchronous code lets JavaScript start waiting work and continue with other tasks, then handle a result when it becomes available.

## Synchronous work runs in order

~~~js
console.log("First");
console.log("Second");
console.log("Third");
~~~

Each line finishes before the next line starts. A long synchronous calculation can keep the page from responding until it finishes.

## Asynchronous work completes later

~~~js
console.log("Start");

setTimeout(() => {
    console.log("Timer finished");
}, 0);

console.log("Continue now");
~~~

The output order is `Start`, `Continue now`, then `Timer finished`. A timer schedules a callback. It does not make CPU-heavy work run in parallel.

## Three common ways to handle results

~~~js
// Callback
setTimeout(() => console.log("Callback result"), 10);

// Promise
Promise.resolve("Promise result").then(console.log);

// async and await
async function showValue() {
    const value = await Promise.resolve("Awaited result");
    console.log(value);
}

showValue();
~~~

Callbacks, promises, and `async` functions are related ways to express future work. Promises are the standard foundation for most modern asynchronous APIs.

## Waiting versus doing CPU work

Waiting for a network response does not occupy the JavaScript thread the whole time. A large loop does. Use a Web Worker for suitable CPU-heavy browser work, while ordinary asynchronous APIs are appropriate for I/O.

## Solved review

1. **Does `setTimeout(fn, 0)` call `fn` before the next line?** No. It schedules the callback for later.
2. **Does an asynchronous network wait block the page's JavaScript thread?** The waiting itself does not.
3. **What is the usual modern result container for future completion?** A Promise.

## Solved exercise

Predict this output order:

~~~js
console.log("A");
setTimeout(() => console.log("B"), 0);
console.log("C");
~~~

The order is `A`, `C`, `B`.

## Solved coding challenge

Create a delayed Promise and handle its result:

~~~js
function waitForLabel(label) {
    return new Promise((resolve) => {
        setTimeout(() => resolve(label), 20);
    });
}

waitForLabel("Loaded").then((value) => console.log(value));
~~~

After the delay, it prints `Loaded`.

| [Previous: Use Static Class Methods](222-use-static-class-methods.md) | [Next: Run Work Without Blocking the Page](224-run-work-without-blocking-the-page.md) |
| --- | ---: |
## References

- [Asynchronous JavaScript](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS)
