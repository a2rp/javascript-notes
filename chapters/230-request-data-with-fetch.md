| [Previous: Trace Work Through the Event Loop](229-trace-work-through-the-event-loop.md) | [Next: Avoid Common Asynchronous Mistakes](231-avoid-common-asynchronous-mistakes.md) |
| --- | ---: |

# 230 - Request Data with Fetch

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 088 to 096, 164, and 226 to 227.  
**Core idea:** `fetch()` returns a Promise for a Response. Check the HTTP status, then read the body with an asynchronous method such as `json()`.

## Request and parse JSON

~~~js
async function loadProfile() {
    const response = await fetch("/api/profile");
    if (!response.ok) {
        throw new Error(`Request failed with status ${response.status}`);
    }
    return response.json();
}

loadProfile().then(console.log).catch((error) => console.error(error.message));
~~~

`fetch` rejects for some network failures, but an HTTP 404 or 500 normally still fulfills with a Response. Check `response.ok` when non-success HTTP status should be treated as an error.

## Send JSON data

~~~js
async function saveSettings(settings) {
    const response = await fetch("/api/settings", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(settings),
    });

    if (!response.ok) throw new Error(`Save failed: ${response.status}`);
    return response.json();
}
~~~

The method, headers, and serialized body describe the request. The server must support the endpoint and expected data format.

## Handle errors for a user interface

~~~js
async function showCatalog() {
    const message = document.querySelector("#message");
    message.textContent = "Loading...";

    try {
        const response = await fetch("/api/catalog");
        if (!response.ok) throw new Error("Catalog is unavailable");
        const items = await response.json();
        message.textContent = `${items.length} items loaded`;
    } catch (error) {
        message.textContent = error.message;
    }
}
~~~

Show a loading state, validate the response, handle failure, and update the page only after data is ready.

## Solved review

1. **Does fetch reject automatically for HTTP 404?** Usually no. Inspect `response.ok` or `response.status`.
2. **What does `response.json()` return?** A Promise for the parsed body.
3. **How should JSON be sent in a POST request?** Serialize it and set `Content-Type: application/json`.

## Solved exercise

Check a response and parse its JSON body:

~~~js
async function readJson(response) {
    if (!response.ok) throw new Error("Bad response");
    return response.json();
}
~~~

For an OK Response, this resolves with its parsed JSON value; otherwise it rejects with `Bad response`.

## Solved coding challenge

Write a loader that returns a readable result and converts failures into a fallback message:

~~~js
async function loadMessage(url) {
    try {
        const response = await fetch(url);
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const data = await response.json();
        return data.message ?? "No message provided";
    } catch (error) {
        return `Could not load: ${error.message}`;
    }
}
~~~

The caller always receives a Promise that fulfills with either the message or the readable fallback.

| [Previous: Trace Work Through the Event Loop](229-trace-work-through-the-event-loop.md) | [Next: Avoid Common Asynchronous Mistakes](231-avoid-common-asynchronous-mistakes.md) |
| --- | ---: |
## References

- [Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
