| [Previous: Run Independent Tasks in Parallel](228-run-independent-tasks-in-parallel.md) | [Next: Request Data with Fetch](230-request-data-with-fetch.md) |
| --- | ---: |

# 229 - Trace Work Through the Event Loop

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 023 to 028 and 223 to 228.  
**Core idea:** JavaScript runs synchronous code on a call stack. The event loop coordinates queued callbacks and Promise reactions when the stack is clear.

## Synchronous code runs first

~~~js
console.log("A");
console.log("B");
~~~

The output is `A`, then `B` because each statement runs on the current call stack.

## Promise reactions and timers

~~~js
console.log("Start");

setTimeout(() => console.log("Timer task"), 0);
Promise.resolve().then(() => console.log("Promise reaction"));

console.log("Finish");
~~~

The order is `Start`, `Finish`, `Promise reaction`, `Timer task`. After the current stack finishes, Promise reactions are processed as microtasks before the next timer task in this example.

## Long tasks delay other work

~~~js
setTimeout(() => console.log("Timer ready"), 0);

const start = Date.now();
while (Date.now() - start < 100) {}
console.log("Loop done");
~~~

The timer callback cannot run while the synchronous loop keeps the stack busy. A long main-thread task can delay rendering and input handling.

## Browser task sources

Timers, user events, network completions, and Promise reactions do not all share one simple queue. For everyday reasoning, identify synchronous work, microtasks such as Promise reactions, and later tasks such as timer or event callbacks.

## Solved review

1. **When can a queued callback run?** After the current call stack becomes available.
2. **Does a Promise reaction run in the middle of synchronous code?** No.
3. **What can delay a ready timer callback?** A busy call stack and earlier queued work.

## Solved exercise

Predict the order:

~~~js
console.log(1);
queueMicrotask(() => console.log(2));
setTimeout(() => console.log(3), 0);
console.log(4);
~~~

The order is `1`, `4`, `2`, `3`.

## Solved coding challenge

Use a Promise reaction and a timer to show their order after synchronous work:

~~~js
const order = [];
setTimeout(() => order.push("timer"), 0);
Promise.resolve().then(() => order.push("microtask"));
order.push("sync");

setTimeout(() => console.log(order), 10);
~~~

The printed array is `["sync", "microtask", "timer"]`.

| [Previous: Run Independent Tasks in Parallel](228-run-independent-tasks-in-parallel.md) | [Next: Request Data with Fetch](230-request-data-with-fetch.md) |
| --- | ---: |
## References

- [Event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model)
