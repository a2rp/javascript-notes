| [Previous: Build Data Visualizations with D3](260-build-data-visualizations-with-d3.md) | [Next: Understand HTTP Requests](262-understand-http-requests.md) |
| --- | ---: |

# 261 - Exchange Data with AJAX

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** JavaScript functions, events, JSON, and basic client-server concepts.  
**Core idea:** AJAX describes requesting data in the background and updating part of a page without reloading the whole document.

## What happens during an AJAX interaction

1. A user action starts a request.
2. The browser sends an HTTP request to a server endpoint.
3. The server returns data, often JSON or XML.
4. JavaScript checks the result and updates the relevant part of the page.

The page remains interactive while an asynchronous request is in progress. AJAX is a technique, not a particular programming language or data format.

## A modern request with Fetch

~~~js
async function loadProfile() {
    const response = await fetch("/api/profile");
    if (!response.ok) {
        throw new Error(`Request failed: ${response.status}`);
    }

    const profile = await response.json();
    document.querySelector("#name").textContent = profile.name;
}

loadProfile().catch((error) => console.error(error));
~~~

Fetch is a common modern choice. Older examples often use `XMLHttpRequest`, which remains useful to recognize and may be required by existing code.

## Keep server and browser responsibilities separate

The browser requests an endpoint. Server code performs private work such as checking permissions or querying a database. Never place database credentials in browser JavaScript.

## Solved review

1. **What does AJAX allow a page to do?** Exchange data in the background and update part of the page.
2. **Does AJAX require XML?** No, JSON and plain text are also common response formats.
3. **Where should database credentials live?** On the server, never in client-side code.

## Solved exercise

After fetching a JSON list, show the first item's name safely:

~~~js
const response = await fetch("/api/items");
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const items = await response.json();
document.querySelector("#first-item").textContent = items[0]?.name ?? "No items";
~~~

The result uses `textContent`, so the returned name is treated as text.

## Solved coding challenge

Add loading, success, and error states to a small request:

~~~js
const status = document.querySelector("#status");
status.textContent = "Loading...";

try {
    const response = await fetch("/api/summary");
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const summary = await response.json();
    status.textContent = summary.message;
} catch {
    status.textContent = "Could not load the summary.";
}
~~~

The user sees a useful message for both successful and failed requests.

| [Previous: Build Data Visualizations with D3](260-build-data-visualizations-with-d3.md) | [Next: Understand HTTP Requests](262-understand-http-requests.md) |
| --- | ---: |
## References

- [AJAX](https://developer.mozilla.org/en-US/docs/Glossary/AJAX)
