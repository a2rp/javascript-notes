| [Previous: Exchange Data with AJAX](261-exchange-data-with-ajax.md) | [Next: Send an XMLHttpRequest](263-send-an-xmlhttprequest.md) |
| --- | ---: |

# 262 - Understand HTTP Requests

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapter 261 and basic client-server concepts.  
**Core idea:** HTTP defines how a client describes a request and how a server returns a status, headers, and optional response body.

## Request parts

An HTTP request commonly includes a method, URL, headers, and sometimes a body. `GET` retrieves data, while `POST` commonly submits data for processing. Other methods include `PUT`, `PATCH`, and `DELETE`.

~~~http
GET /api/books?limit=10 HTTP/1.1
Accept: application/json
~~~

The request asks for a resource and says JSON is an acceptable response format.

## Response parts

~~~http
HTTP/1.1 200 OK
Content-Type: application/json

{"count":10}
~~~

The status communicates the result, headers describe the response, and the body contains data. Common status families include 2xx success, 3xx redirection, 4xx client errors, and 5xx server errors.

## Same-origin rules

Browsers restrict scripts from reading responses from another origin unless the server allows that access with CORS headers. A page cannot solve this by changing its own request code alone; the API server must authorize the origin.

## Solved review

1. **What are common parts of a request?** Method, URL, headers, and sometimes a body.
2. **What does a 404 status usually indicate?** The requested resource was not found.
3. **Who configures CORS permission?** The server that returns the response.

## Solved exercise

Choose a method to retrieve a list without changing server data:

~~~js
fetch("/api/books", { method: "GET" });
~~~

`GET` is the suitable method for retrieving the list.

## Solved coding challenge

Request JSON and distinguish a server error from a valid response:

~~~js
const response = await fetch("/api/books");
if (!response.ok) {
    throw new Error(`Books request failed with ${response.status}`);
}
const books = await response.json();
console.log(books.length);
~~~

The code checks the HTTP status before parsing the JSON body.

| [Previous: Exchange Data with AJAX](261-exchange-data-with-ajax.md) | [Next: Send an XMLHttpRequest](263-send-an-xmlhttprequest.md) |
| --- | ---: |
## References

- [HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
