# Chapter 164 - Request Data with Fetch

| Previous | Next |
| --- | --- |
| [Work with Browser Cookies](163-work-with-browser-cookies.md) | [Understand JSON Data](165-understand-json-data.md) |

The Fetch API sends network requests and returns a Promise for a `Response`. It can request files or communicate with an API. Fetch is asynchronous, so the page can continue responding while a request is pending.

## Read a text response

~~~js
async function loadMessage() {
    const response = await fetch("/message.txt");
    if (!response.ok) throw new Error(`Request failed: ${response.status}`);
    return response.text();
}

loadMessage()
    .then((message) => console.log(message))
    .catch((error) => console.error(error.message));
~~~

`fetch()` does not reject just because the server returns an HTTP error such as 404. Check `response.ok` or `response.status`. Network failures and aborts reject the Promise.

## Read JSON and show a loading state

~~~js
const output = document.querySelector("#output");

async function loadProfile() {
    output.textContent = "Loading profile...";
    try {
        const response = await fetch("/api/profile");
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const profile = await response.json();
        output.textContent = `Hello, ${profile.name ?? "visitor"}.`;
    } catch (error) {
        output.textContent = `Could not load profile: ${error.message}`;
    }
}
~~~

Common response readers include `text()`, `json()`, `blob()`, and `arrayBuffer()`. A response body is generally consumed once, so read it using the method that matches its format.

## Send JSON

~~~js
const response = await fetch("/api/notes", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "Practice", done: false }),
});
if (!response.ok) throw new Error(`Save failed: ${response.status}`);
~~~

The server must validate and authorize every request. A client-side request does not make input trustworthy.

## Exercises with answers

1. **Does a 404 response make `fetch()` reject?** No, check `response.ok` or `response.status`.
2. **Which response method reads JSON data?** `response.json()`.
3. **How do you send JSON in a POST body?** Set the JSON content type and use `JSON.stringify()` for the body.

### Coding challenge with solution

Load a text file and display a useful error if loading fails.

~~~js
const messageBox = document.querySelector("#message");

async function showMessage() {
    try {
        const response = await fetch("/welcome.txt");
        if (!response.ok) throw new Error(`Server returned ${response.status}`);
        messageBox.textContent = await response.text();
    } catch (error) {
        messageBox.textContent = `Message unavailable: ${error.message}`;
    }
}

showMessage();
~~~

| Previous | Next |
| --- | --- |
| [Work with Browser Cookies](163-work-with-browser-cookies.md) | [Understand JSON Data](165-understand-json-data.md) |
## References

- [Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
