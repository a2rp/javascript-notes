| [Previous: Send an XMLHttpRequest](263-send-an-xmlhttprequest.md) | [Next: Read XML from a Request](265-read-xml-from-a-request.md) |
| --- | ---: |

# 264 - Handle XMLHttpRequest Responses

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapter 263 and JSON.  
**Core idea:** Process an XHR response after it finishes, and check its HTTP status separately from network errors.

## Use the load event and status

~~~js
const request = new XMLHttpRequest();
request.onload = () => {
    if (request.status >= 200 && request.status < 300) {
        console.log(request.responseText);
    } else {
        console.error(`Server returned ${request.status}`);
    }
};
request.onerror = () => console.error("Network connection failed");
request.open("GET", "/api/message", true);
request.send();
~~~

The `load` event means the request completed at the transport level. It does not guarantee that the HTTP status represents success. `error` handles a network-level failure.

## Parse JSON safely

~~~js
request.onload = () => {
    if (request.status < 200 || request.status >= 300) return;
    try {
        const data = JSON.parse(request.responseText);
        console.log(data.message);
    } catch (error) {
        console.error("Response was not valid JSON", error);
    }
};
~~~

The server should send an appropriate content type and valid data. Do not assume that every response body is JSON.

## Understand readyState

The `readyState` property describes request progress. The value `XMLHttpRequest.DONE` means the operation is complete. In most code, the `load` event is easier to read than manually checking every state change.

## Solved review

1. **Does `load` mean the status is successful?** No, check the HTTP status code.
2. **How does `error` differ from a 404?** `error` indicates a network-level failure; 404 is an HTTP response from a server.
3. **Why can JSON parsing fail?** The response may be empty, malformed, or not JSON.

## Solved exercise

Display a successful response as text and an HTTP failure as a status message:

~~~js
request.onload = () => {
    output.textContent = request.status >= 200 && request.status < 300
        ? request.responseText
        : `Request failed: ${request.status}`;
};
~~~

The output shows the response only for a 2xx status.

## Solved coding challenge

Write a helper that resolves JSON only for successful status codes:

~~~js
function requestJson(url) {
    return new Promise((resolve, reject) => {
        const xhr = new XMLHttpRequest();
        xhr.onload = () => {
            if (xhr.status < 200 || xhr.status >= 300) {
                reject(new Error(`HTTP ${xhr.status}`));
                return;
            }
            try {
                resolve(JSON.parse(xhr.responseText));
            } catch (error) {
                reject(error);
            }
        };
        xhr.onerror = () => reject(new Error("Network error"));
        xhr.open("GET", url, true);
        xhr.send();
    });
}
~~~

Callers can use `.then` and `.catch` to process the parsed result or error.

| [Previous: Send an XMLHttpRequest](263-send-an-xmlhttprequest.md) | [Next: Read XML from a Request](265-read-xml-from-a-request.md) |
| --- | ---: |
## References

- [XMLHttpRequest: handling response](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest)
