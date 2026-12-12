# Chapter 120 - Debug Asynchronous JavaScript

| Previous | Next |
| --- | --- |
| [Read Common JavaScript Error Messages](119-read-common-javascript-error-messages.md) | [Use an Asynchronous Debugging Checklist](121-use-an-asynchronous-debugging-checklist.md) |

Asynchronous work completes later, so its output may appear after other code. Debug it by tracking when each step begins and ends, inspecting the returned Promise, and handling rejected work.

## Follow the sequence

~~~js
console.log("A: before request");

Promise.resolve("loaded data").then((data) => {
    console.log("C: result", data);
});

console.log("B: after scheduling request");
~~~

The order is A, B, then C. The callback runs after the current synchronous code.

## Inspect a fetch response

~~~js
async function loadJson(url) {
    const response = await fetch(url);
    console.log("Response status:", response.status);

    if (!response.ok) {
        throw new Error(`Request failed with status ${response.status}`);
    }

    const data = await response.json();
    console.log("Parsed data:", data);
    return data;
}
~~~

`fetch()` rejects for some network failures, but an HTTP response such as 404 still fulfills with a response object. Check `response.ok` before parsing or using the data.

## Catch asynchronous failures

~~~js
async function showItems() {
    try {
        const items = await loadJson("/items.json");
        console.log(items);
    } catch (error) {
        console.error("Could not load items:", error);
    }
}
~~~

The Network panel can show whether a request was sent, its status, and the response body. Check the URL, status code, and response shape before assuming the bug is in your rendering logic.

## Return promises from helper functions

~~~js
function getItems() {
    return fetch("/items.json").then((response) => {
        if (!response.ok) throw new Error("Items request failed");
        return response.json();
    });
}
~~~

Without `return`, a caller cannot await the promise produced inside the helper.

## Pause at asynchronous boundaries

Set breakpoints on `await`, inside `.then()` callbacks, and in the error handler. When paused, inspect the request response, parsed data, and values used after the asynchronous step. Browser developer tools can show asynchronous call stacks, though the details vary.

## Exercises with answers

1. **Why can a log after a request appear before the response log?**

   The request is asynchronous, so the current synchronous code continues while the request is pending.

2. **Does a 404 response automatically reject `fetch()`?**

   No. Check `response.ok` and handle unsuccessful HTTP statuses.

3. **What happens if a helper starts a promise chain but does not return it?**

   Its caller receives `undefined` instead of the promise and cannot wait for its result.

### Coding challenge with solution

Complete a function that fetches JSON, checks its status, logs the loaded value, and returns the data. Catch errors in the caller.

~~~js
async function fetchItems(url) {
    const response = await fetch(url);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);

    const items = await response.json();
    console.log("Loaded items:", items);
    return items;
}

async function run() {
    try {
        await fetchItems("/items.json");
    } catch (error) {
        console.error("Items unavailable:", error.message);
    }
}
~~~

| Previous | Next |
| --- | --- |
| [Read Common JavaScript Error Messages](119-read-common-javascript-error-messages.md) | [Use an Asynchronous Debugging Checklist](121-use-an-asynchronous-debugging-checklist.md) |
## References

- [Chrome DevTools async debugging](https://developer.chrome.com/docs/devtools/javascript/)
