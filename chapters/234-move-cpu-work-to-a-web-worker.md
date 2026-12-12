| [Previous: Cancel Requests with AbortController](233-cancel-requests-with-abortcontroller.md) | [Next: Use the Promise Reference](235-use-the-promise-reference.md) |
| --- | ---: |

# 234 - Move CPU Work to a Web Worker

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 088 to 096, 102 to 104, 223 to 233. You should know promises and JavaScript modules.  
**Core idea:** A Web Worker runs JavaScript in a separate worker context so suitable CPU-heavy work does not occupy the page's main thread.

## Start a module worker

In the page's JavaScript module:

~~~js
const worker = new Worker("./count-worker.js", { type: "module" });

worker.addEventListener("message", (event) => {
    console.log("Worker result:", event.data);
});

worker.addEventListener("error", (event) => {
    console.error("Worker failed:", event.message);
});

worker.postMessage({ limit: 1000 });
~~~

In `count-worker.js`:

~~~js
self.addEventListener("message", (event) => {
    const total = event.data.limit * (event.data.limit + 1) / 2;
    self.postMessage({ total });
});
~~~

The page and worker send messages instead of directly sharing ordinary JavaScript variables.

## Use a worker for suitable work

Workers cannot directly access the page DOM. Use them for CPU-heavy calculations, parsing, or data transformations when the work can be isolated. Simple work is usually clearer on the main thread.

## Terminate when finished

~~~js
worker.terminate();
~~~

`terminate()` stops a worker immediately. A worker can also call `self.close()` to end its own execution.

## Transfer large data

Some transferable values can move ownership between contexts instead of being copied. For example, an `ArrayBuffer` may be transferred with `postMessage(message, [buffer])`; the sender can no longer use the transferred buffer afterward.

## Solved review

1. **Can a dedicated worker query the page DOM directly?** No.
2. **How does the page receive a worker result?** Through a `message` event or a Promise wrapper around messages.
3. **What does termination do?** It stops that worker immediately.

## Solved exercise

Send a value and handle the worker's reply:

~~~js
worker.addEventListener("message", (event) => console.log(event.data));
worker.postMessage({ action: "calculate", value: 8 });
~~~

The worker must listen for the message and call `self.postMessage(...)` with its result.

## Solved coding challenge

Create a worker request helper that resolves on the next worker message:

~~~js
function askWorker(worker, data) {
    return new Promise((resolve, reject) => {
        const onMessage = (event) => {
            worker.removeEventListener("message", onMessage);
            worker.removeEventListener("error", onError);
            resolve(event.data);
        };

        const onError = (event) => reject(new Error(event.message));
        worker.addEventListener("message", onMessage);
        worker.addEventListener("error", onError);
        worker.postMessage(data);
    });
}
~~~

The helper resolves with the message data. A production helper should also define timeout and cleanup behavior for a worker that never replies.

| [Previous: Cancel Requests with AbortController](233-cancel-requests-with-abortcontroller.md) | [Next: Use the Promise Reference](235-use-the-promise-reference.md) |
| --- | ---: |
## References

- [Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)
