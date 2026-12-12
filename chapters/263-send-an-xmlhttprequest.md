| [Previous: Understand HTTP Requests](262-understand-http-requests.md) | [Next: Handle XMLHttpRequest Responses](264-handle-xmlhttprequest-responses.md) |
| --- | ---: |

# 263 - Send an XMLHttpRequest

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapters 261 and 262.  
**Core idea:** `XMLHttpRequest` sends browser requests through a sequence of setup, configuration, and send steps.

## Send a GET request

~~~js
const request = new XMLHttpRequest();
request.open("GET", "/api/announcements", true);
request.send();
~~~

The third `open` argument enables asynchronous behavior. Asynchronous requests let the page continue running while the response is in transit. Avoid synchronous requests on the main page because they block the interface.

## Send form data with POST

~~~js
const request = new XMLHttpRequest();
request.open("POST", "/api/feedback", true);
request.setRequestHeader("Content-Type", "application/json");
request.send(JSON.stringify({ message: "Clear notes" }));
~~~

Set request headers after `open` and before `send`. A GET request normally puts query values in its URL rather than sending a request body.

## Listen for completion and errors

~~~js
request.onload = () => {
    console.log(request.status, request.responseText);
};
request.onerror = () => {
    console.error("Network request failed");
};
~~~

Install handlers before calling `send` so a fast response cannot finish before the code is ready to process it.

## Solved review

1. **What does `open` configure?** The request method, destination URL, and optionally whether it is asynchronous.
2. **When should `setRequestHeader` be called?** After `open` and before `send`.
3. **What does `send(body)` do for a GET request?** A GET body is ignored; put query parameters in the URL.

## Solved exercise

Send a GET request and log its text response:

~~~js
const request = new XMLHttpRequest();
request.onload = () => console.log(request.responseText);
request.open("GET", "/status.txt", true);
request.send();
~~~

The callback logs the response text when the request completes.

## Solved coding challenge

Submit a JSON object and handle an HTTP response:

~~~js
const request = new XMLHttpRequest();
request.onload = () => {
    if (request.status >= 200 && request.status < 300) {
        console.log("Saved", request.responseText);
    } else {
        console.error(`Save failed: ${request.status}`);
    }
};
request.onerror = () => console.error("Network error");
request.open("POST", "/api/notes", true);
request.setRequestHeader("Content-Type", "application/json");
request.send(JSON.stringify({ title: "AJAX practice" }));
~~~

The example handles both HTTP failure statuses and network errors.

| [Previous: Understand HTTP Requests](262-understand-http-requests.md) | [Next: Handle XMLHttpRequest Responses](264-handle-xmlhttprequest-responses.md) |
| --- | ---: |
## References

- [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest)
