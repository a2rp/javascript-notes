| [Previous: Connect Browser Requests to PHP](266-connect-browser-requests-to-php.md) | [Next: Retrieve Database Data through an Endpoint](268-retrieve-database-data-through-an-endpoint.md) |
| --- | ---: |

# 267 - Connect Browser Requests to ASP

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapters 261 to 264 and basic server concepts.  
**Core idea:** An ASP endpoint runs on the server and responds to browser requests; JavaScript communicates with it through the same HTTP interface used for other backends.

## A simple Classic ASP response

~~~asp
<%
Response.ContentType = "application/json"
Response.Write "{""message"":""Hello from ASP""}"
%>
~~~

This is a small illustration of server-generated output. Classic ASP is an older server technology. Existing applications may use it, while new projects often use a currently supported backend platform.

## Request an ASP endpoint

~~~js
async function loadMessage() {
    const response = await fetch("/api/message.asp");
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();
    document.querySelector("#message").textContent = data.message;
}
~~~

The browser does not need to know which server language produced the response. The endpoint contract, headers, status, and response format matter to the client.

## Keep output valid and safe

Server code must encode values correctly for JSON and avoid building output by unsafe string concatenation with untrusted input. Use tested JSON serialization support and parameterized database access where applicable.

## Solved review

1. **Does browser JavaScript run the ASP file?** No, the server executes it and sends its response.
2. **What should a client depend on?** A documented endpoint contract and response format.
3. **Should a server concatenate untrusted text into JSON?** No, use a JSON serializer and validate input.

## Solved exercise

Set up an ASP endpoint to return a JSON response and request it:

~~~js
const response = await fetch("/api/status.asp");
const status = await response.json();
console.log(status.ready);
~~~

The server endpoint must return valid JSON and the matching response content type.

## Solved coding challenge

Show a readiness message only after the ASP endpoint succeeds:

~~~js
try {
    const response = await fetch("/api/status.asp");
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();
    document.querySelector("#status").textContent = data.ready
        ? "Service is ready"
        : "Service is unavailable";
} catch {
    document.querySelector("#status").textContent = "Could not reach the service";
}
~~~

Both a negative readiness value and a failed request produce a clear message.

| [Previous: Connect Browser Requests to PHP](266-connect-browser-requests-to-php.md) | [Next: Retrieve Database Data through an Endpoint](268-retrieve-database-data-through-an-endpoint.md) |
| --- | ---: |
## References

- [ASP.NET Core web APIs](https://learn.microsoft.com/en-us/aspnet/core/web-api/)
