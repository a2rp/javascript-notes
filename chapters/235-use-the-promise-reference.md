| [Previous: Move CPU Work to a Web Worker](234-move-cpu-work-to-a-web-worker.md) | [Organize Code with JavaScript Modules](236-organize-code-with-javascript-modules.md) |
| --- | ---: |

# 235 - Use the Promise Reference

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 088 to 096 and 223 to 234.  
**Core idea:** Promise instance methods handle one promise's result, while static methods combine or create promises.

## Instance methods

| Method | Purpose |
| --- | --- |
| `.then(onFulfilled, onRejected)` | Register handlers and return a new Promise |
| `.catch(onRejected)` | Handle a rejection and return a new Promise |
| `.finally(onFinally)` | Run cleanup after settlement |

~~~js
Promise.resolve(5)
    .then((value) => value * 2)
    .finally(() => console.log("Finished"))
    .then(console.log);
~~~

The cleanup callback does not receive the fulfillment value. Normally, `.finally` keeps the original result or rejection.

## Static creation methods

~~~js
const completed = Promise.resolve("ready");
const failed = Promise.reject(new Error("not ready"));
~~~

Use `Promise.resolve` or `Promise.reject` to create an already-settled Promise. Attach a rejection handler to rejected promises.

## Static combination methods

| Method | Fulfillment behavior | Rejection behavior |
| --- | --- | --- |
| `Promise.all(iterable)` | All values fulfill, returning ordered results | Rejects when an input rejects |
| `Promise.allSettled(iterable)` | Every input settles, returning status records | Does not reject because an input rejected |
| `Promise.race(iterable)` | Follows the first settled input | Follows the first settled input if it rejects |
| `Promise.any(iterable)` | Follows the first fulfilled input | Rejects with `AggregateError` if all reject |

Every method accepts an iterable. Non-Promise values are treated as already fulfilled values.

## Solved review

1. **Which method handles only rejection?** `.catch`.
2. **Which static method returns each input's status?** `Promise.allSettled`.
3. **Which method succeeds when any input fulfills?** `Promise.any`.
4. **Does `Promise.race` cancel the other inputs?** No.

## Solved exercise

Multiply values after all promises fulfill:

~~~js
Promise.all([Promise.resolve(3), Promise.resolve(4)])
    .then(([first, second]) => first * second)
    .then(console.log);
~~~

The result is `12`.

## Solved coding challenge

Create a function that reports each operation as a readable status line:

~~~js
async function reportPromises(promises) {
    const results = await Promise.allSettled(promises);
    return results.map((result, index) => result.status === "fulfilled"
        ? `Task ${index + 1}: ${result.value}`
        : `Task ${index + 1} failed: ${result.reason.message}`);
}

reportPromises([Promise.resolve("Saved"), Promise.reject(new Error("Offline"))])
    .then(console.log);
~~~

The result is `["Task 1: Saved", "Task 2 failed: Offline"]`.

| [Previous: Move CPU Work to a Web Worker](234-move-cpu-work-to-a-web-worker.md) | [Organize Code with JavaScript Modules](236-organize-code-with-javascript-modules.md) |
| --- | ---: |
## References

- [Promise reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
