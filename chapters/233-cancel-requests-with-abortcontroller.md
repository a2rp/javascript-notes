| [Previous: Debug Asynchronous JavaScript](232-debug-asynchronous-javascript.md) | [Next: Move CPU Work to a Web Worker](234-move-cpu-work-to-a-web-worker.md) |
| --- | ---: |

# 233 - Cancel Requests with AbortController

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 093 to 096, 226 to 232.  
**Core idea:** An `AbortController` provides a signal that supported asynchronous operations can observe to stop work such as a fetch request.

## Abort a fetch request

~~~js
const controller = new AbortController();

async function loadResults() {
    try {
        const response = await fetch("/api/results", {
            signal: controller.signal,
        });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return await response.json();
    } catch (error) {
        if (error.name === "AbortError") {
            console.log("Request cancelled");
            return null;
        }
        throw error;
    }
}

const resultPromise = loadResults();
controller.abort();
~~~

Pass `controller.signal` to `fetch`. Calling `abort()` signals cancellation. The request usually rejects with an `AbortError`, which should be handled separately from ordinary failures.

## Add a timeout signal

~~~js
const signal = AbortSignal.timeout(3000);
const response = await fetch("/api/summary", { signal });
~~~

`AbortSignal.timeout` creates a signal that aborts after its time limit in environments that support it. Some environments also support combining signals with `AbortSignal.any`.

## Cancel stale search requests

~~~js
let activeController;

async function search(query) {
    activeController?.abort();
    activeController = new AbortController();

    const response = await fetch(`/api/search?q=${encodeURIComponent(query)}`, {
        signal: activeController.signal,
    });
    return response.json();
}
~~~

Canceling the earlier request can prevent outdated search work from continuing. Still handle abort rejections at the caller.

## Solved review

1. **What do you pass to fetch to make it abortable?** `controller.signal`.
2. **What does `controller.abort()` do?** It signals cancellation to operations using that signal.
3. **Should an abort be presented as a network failure?** Usually it should be handled as an intentional cancellation.

## Solved exercise

Create a controller and attach its signal to a request:

~~~js
const controller = new AbortController();
const request = fetch("/api/items", { signal: controller.signal });
controller.abort();
~~~

The request is signaled to abort. The returned Promise must still have rejection handling.

## Solved coding challenge

Write a loader that returns `null` for cancellation and rethrows other errors:

~~~js
async function cancellableJson(url, signal) {
    try {
        const response = await fetch(url, { signal });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return await response.json();
    } catch (error) {
        if (error.name === "AbortError") return null;
        throw error;
    }
}
~~~

An aborted request resolves from this helper with `null`; other failures remain rejected.

| [Previous: Debug Asynchronous JavaScript](232-debug-asynchronous-javascript.md) | [Next: Move CPU Work to a Web Worker](234-move-cpu-work-to-a-web-worker.md) |
| --- | ---: |
## References

- [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
