# Chapter 178 - Run Background Work with Web Workers

| Previous | Next |
| --- | --- |
| [Validate Input with the Validation API](177-validate-input-with-the-validation-api.md) | [Understand Temporal Date and Time](179-understand-temporal-date-and-time.md) |

A Web Worker runs JavaScript on a background thread so CPU-heavy work does not block the page's main thread. The page and worker communicate by sending messages. A worker cannot directly use `window`, `document`, or DOM elements.

## Create a worker file

In `worker.js`:

~~~js
self.addEventListener("message", (event) => {
    const limit = Number(event.data);
    if (!Number.isSafeInteger(limit) || limit < 0) {
        self.postMessage({ error: "Send a non-negative whole number." });
        return;
    }

    let total = 0;
    for (let number = 1; number <= limit; number += 1) total += number;
    self.postMessage({ total });
});
~~~

`self` is the worker's global scope. Messages are structured-cloned, so send data rather than functions or DOM nodes.

## Create and communicate with a worker

~~~js
const result = document.querySelector("#result");
const worker = new Worker("worker.js");

worker.addEventListener("message", (event) => {
    result.textContent = event.data.error ?? `Total: ${event.data.total}`;
});
worker.addEventListener("error", () => {
    result.textContent = "The background task failed.";
});
worker.postMessage(100000);

// When the task is no longer needed:
worker.terminate();
~~~

Workers usually need to be served over HTTP or HTTPS rather than opened from a local file. Keep the worker script path correct and terminate long-lived workers when they are no longer needed. A worker is useful for meaningful CPU work, not tiny calculations.

## Exercises with answers

1. **Can a worker change a page element directly?** No. It sends a message and the main thread updates the DOM.
2. **How does the page send data to the worker?** `worker.postMessage(value)`.
3. **How can the page stop a worker?** Call `worker.terminate()`.

### Coding challenge with solution

Create a worker that squares a number and returns the answer.

`square-worker.js`:

~~~js
self.addEventListener("message", ({ data }) => {
    const number = Number(data);
    if (!Number.isFinite(number)) {
        self.postMessage({ error: "Send a finite number." });
        return;
    }
    self.postMessage({ answer: number * number });
});
~~~

Main page script:

~~~js
const squareResult = document.querySelector("#square-result");
const squareWorker = new Worker("square-worker.js");
squareWorker.addEventListener("message", ({ data }) => {
    squareResult.textContent = data.error ?? `Square: ${data.answer}`;
});
squareWorker.postMessage(9);
~~~

| Previous | Next |
| --- | --- |
| [Validate Input with the Validation API](177-validate-input-with-the-validation-api.md) | [Understand Temporal Date and Time](179-understand-temporal-date-and-time.md) |
## References

- [Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)
