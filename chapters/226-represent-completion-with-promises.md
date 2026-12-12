| [Previous: Schedule Future Work with Callbacks](225-schedule-future-work-with-callbacks.md) | [Next: Write Promise-Based Functions with async](227-write-promise-based-functions-with-async.md) |
| --- | ---: |

# 226 - Represent Completion with Promises

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 088 to 092 and 223 to 225.  
**Core idea:** A Promise represents a value that may be available now, later, or never because the operation failed.

## Promise states

A Promise is pending, fulfilled with a value, or rejected with a reason. It settles only once.

~~~js
const saved = Promise.resolve({ id: 8, title: "Draft" });
saved.then((record) => console.log(record.title));
~~~

`then` registers a fulfillment handler and returns a new Promise.

## Create a Promise for an operation

~~~js
function waitForNumber(number) {
    return new Promise((resolve) => {
        setTimeout(() => resolve(number), 20);
    });
}

waitForNumber(5).then((value) => console.log(value + 1));
~~~

Call `resolve` when the result is ready and `reject` when the operation cannot complete.

## Chain results and failures

~~~js
Promise.resolve(4)
    .then((value) => value * 3)
    .then((value) => `Total: ${value}`)
    .then(console.log)
    .catch((error) => console.error(error));
~~~

Returning a normal value fulfills the next Promise. Returning another Promise makes the chain wait for it. Throwing an error rejects the next Promise.

## Finally for cleanup

~~~js
Promise.resolve("done")
    .finally(() => console.log("Cleanup runs"))
    .then(console.log);
~~~

`finally` runs after settlement and normally preserves the previous result or rejection unless the `finally` callback itself fails.

## Solved review

1. **What are the three Promise states?** Pending, fulfilled, and rejected.
2. **What should a `.then` callback return to pass a value forward?** The next value or Promise.
3. **What does `.catch` handle?** Rejections earlier in the chain.

## Solved exercise

Turn a successful Promise result into a message:

~~~js
Promise.resolve(12)
    .then((value) => value * 2)
    .then((value) => `Score: ${value}`)
    .then(console.log);
~~~

The result is `Score: 24`.

## Solved coding challenge

Create an operation that rejects invalid input and resolves valid input:

~~~js
function validateName(name) {
    return new Promise((resolve, reject) => {
        if (typeof name !== "string" || name.trim() === "") {
            reject(new Error("A name is required"));
            return;
        }
        resolve(name.trim());
    });
}

validateName("  Noor  ").then(console.log).catch((error) => console.log(error.message));
~~~

It fulfills with `Noor`.

| [Previous: Schedule Future Work with Callbacks](225-schedule-future-work-with-callbacks.md) | [Next: Write Promise-Based Functions with async](227-write-promise-based-functions-with-async.md) |
| --- | ---: |
## References

- [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
