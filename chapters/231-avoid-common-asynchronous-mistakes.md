| [Previous: Request Data with Fetch](230-request-data-with-fetch.md) | [Next: Debug Asynchronous JavaScript](232-debug-asynchronous-javascript.md) |
| --- | ---: |

# 231 - Avoid Common Asynchronous Mistakes

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 088 to 096 and 223 to 230.  
**Core idea:** Make asynchronous order, rejection handling, and value flow explicit. Many bugs come from forgetting that a Promise must be awaited or returned.

## Mistake: forgetting to await

~~~js
async function readCount() {
    return 7;
}

const countPromise = readCount();
console.log(countPromise);
~~~

`countPromise` is a Promise, not the number `7`. Use `await countPromise` inside an async function or `.then` outside it.

## Mistake: not returning from a chain

~~~js
function loadLabel() {
    return fetch("/api/label")
        .then((response) => response.json())
        .then((data) => data.label);
}
~~~

Return the chain so the caller can await it and observe its result or error.

## Mistake: using forEach with await

~~~js
async function processAll(items, process) {
    for (const item of items) {
        await process(item);
    }
}
~~~

This is sequential. `items.forEach(async ...)` does not wait for all callbacks. Use a `for...of` loop for sequential work or `Promise.all(items.map(process))` for independent work.

## Mistake: swallowing errors

~~~js
async function loadData() {
    try {
        return await fetch("/api/data");
    } catch (error) {
        console.error(error);
        throw error;
    }
}
~~~

Log and rethrow when callers still need to know the operation failed. Return a deliberate fallback only when that is the intended behavior.

## Solved review

1. **What does an async function call produce immediately?** A Promise.
2. **Does `forEach` wait for async callbacks?** No.
3. **What must a `.then` callback do to pass a Promise onward?** Return the value or Promise.

## Solved exercise

Fix the missing return so a caller can await the result:

~~~js
function getValue() {
    return Promise.resolve(12).then((value) => value * 2);
}

getValue().then(console.log);
~~~

It prints `24`.

## Solved coding challenge

Process independent inputs concurrently and return every converted value:

~~~js
async function convertAll(values, convert) {
    return Promise.all(values.map((value) => convert(value)));
}

convertAll([1, 2, 3], async (value) => value * 10).then(console.log);
~~~

The result is `[10, 20, 30]`.

| [Previous: Request Data with Fetch](230-request-data-with-fetch.md) | [Next: Debug Asynchronous JavaScript](232-debug-asynchronous-javascript.md) |
| --- | ---: |
## References

- [Using promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)
