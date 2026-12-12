| [Previous: Learn the Asynchronous JavaScript Path](223-learn-the-asynchronous-javascript-path.md) | [Next: Schedule Future Work with Callbacks](225-schedule-future-work-with-callbacks.md) |
| --- | ---: |

# 224 - Run Work Without Blocking the Page

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 023 to 028 and 223.  
**Core idea:** JavaScript can schedule a result for later while the current code continues. Asynchronous does not mean every operation runs at the same time.

## A timer schedules a callback

~~~js
console.log("Begin");
setTimeout(() => console.log("Later"), 100);
console.log("End");
~~~

`End` appears before `Later`. The delay is a minimum wait before the callback is eligible to run, not an exact execution time.

## Promise reactions run after current code

~~~js
console.log("one");
Promise.resolve().then(() => console.log("two"));
console.log("three");
~~~

The output is `one`, `three`, `two`. Promise reactions use the microtask queue, which is processed after the current synchronous work.

## A timer does not speed up heavy work

~~~js
setTimeout(() => {
    const end = Date.now() + 100;
    while (Date.now() < end) {}
    console.log("CPU task finished");
}, 0);
~~~

When that loop runs, it occupies the main thread. Use a Web Worker or split appropriate work into smaller pieces if the interface must stay responsive.

## Solved review

1. **Is a timer's delay an exact promise of when the callback runs?** No, it is a minimum delay before scheduling eligibility.
2. **Do Promise callbacks run before the current call stack finishes?** No.
3. **Does wrapping a CPU loop in `setTimeout` move it to another thread?** No.

## Solved exercise

Arrange the code so the synchronous message appears before the scheduled message:

~~~js
setTimeout(() => console.log("Scheduled"), 0);
console.log("Synchronous");
~~~

It prints `Synchronous` and then `Scheduled`.

## Solved coding challenge

Write a helper that resolves a supplied value after a delay:

~~~js
function afterDelay(value, delay) {
    return new Promise((resolve) => setTimeout(() => resolve(value), delay));
}

afterDelay(6, 5).then((value) => console.log(value * 7));
~~~

It prints `42` after the timer completes.

| [Previous: Learn the Asynchronous JavaScript Path](223-learn-the-asynchronous-javascript-path.md) | [Next: Schedule Future Work with Callbacks](225-schedule-future-work-with-callbacks.md) |
| --- | ---: |
## References

- [Concurrency model and event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model)
