| [Previous: Read XML from a Request](265-read-xml-from-a-request.md) | [Next: Connect Browser Requests to ASP](267-connect-browser-requests-to-asp.md) |
| --- | ---: |

# 266 - Connect Browser Requests to PHP

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapters 261 to 264 and basic PHP awareness.  
**Core idea:** JavaScript calls a PHP endpoint over HTTP; PHP runs on the server and returns a response such as JSON.

## PHP returns JSON

~~~php
<?php
header('Content-Type: application/json; charset=utf-8');
echo json_encode([
    'message' => 'Welcome back',
    'unreadCount' => 3
]);
~~~

The PHP file is executed by a configured server. The browser receives its output, not the PHP source.

## Request the endpoint

~~~js
async function showDashboard() {
    const response = await fetch("/api/dashboard.php");
    if (!response.ok) throw new Error(`HTTP ${response.status}`);

    const dashboard = await response.json();
    document.querySelector("#greeting").textContent = dashboard.message;
    document.querySelector("#unread").textContent = String(dashboard.unreadCount);
}
~~~

Keep user-specific output protected by server-side authentication and authorization. Validate request values on the server even if the browser also validates them.

## Send form data

~~~js
const formData = new FormData(document.querySelector("#feedback-form"));
const response = await fetch("/api/feedback.php", {
    method: "POST",
    body: formData,
});
~~~

When using `FormData`, the browser supplies the multipart content type and boundary. Do not manually set that header.

## Solved review

1. **Where does PHP execute?** On the server.
2. **Why set the JSON content type?** It identifies the response body format for clients and tools.
3. **Can client-side validation replace server validation?** No, client input can be changed or bypassed.

## Solved exercise

Return a JSON success message from PHP:

~~~php
<?php
header('Content-Type: application/json; charset=utf-8');
echo json_encode(['saved' => true]);
~~~

The browser can parse the response with `response.json()`.

## Solved coding challenge

Post a message as JSON and show the server's result:

~~~js
const response = await fetch("/api/message.php", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ message: "Hello from the browser" }),
});
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const result = await response.json();
document.querySelector("#result").textContent = result.status;
~~~

The endpoint must read and validate the JSON request body before returning its result.

| [Previous: Read XML from a Request](265-read-xml-from-a-request.md) | [Next: Connect Browser Requests to ASP](267-connect-browser-requests-to-asp.md) |
| --- | ---: |
## References

- [PHP manual: handling forms](https://www.php.net/manual/en/tutorial.forms.php)
