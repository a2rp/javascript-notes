# Chapter 170 - Load and Send JSON Data

| Previous | Next |
| --- | --- |
| [Convert JavaScript Values to JSON Text](169-convert-javascript-values-to-json-text.md) | [Display JSON Data in a Page](171-display-json-data-in-a-page.md) |

JSON files and APIs commonly provide structured data. Use Fetch to request it and `response.json()` to read and parse a JSON response.

## Load a JSON file

~~~js
async function loadLessons() {
    const response = await fetch("/data/lessons.json");
    if (!response.ok) throw new Error(`Could not load lessons: ${response.status}`);
    const lessons = await response.json();
    return lessons;
}
~~~

`response.json()` already parses the body. Do not call `JSON.parse()` on the returned object again. Validate the result's shape before using it.

~~~js
const lessons = await loadLessons();
if (!Array.isArray(lessons)) throw new TypeError("Expected a list of lessons");
~~~

## Send JSON to an API

~~~js
async function createNote(note) {
    const response = await fetch("/api/notes", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(note),
    });
    if (!response.ok) throw new Error(`Save failed: ${response.status}`);
    return response.json();
}
~~~

The API must validate input and decide whether the current user may perform the action. Never assume client input is safe.

## Exercises with answers

1. **Which method parses a Fetch response containing JSON?** `response.json()`.
2. **Should its result be passed to `JSON.parse()`?** No, it is already a JavaScript value.
3. **What must be checked before treating the request as successful?** `response.ok` or the status code.

### Coding challenge with solution

Load a JSON file containing `{ "message": "Ready" }` and show the message with error handling.

~~~js
const messageOutput = document.querySelector("#message-output");

async function showServerMessage() {
    try {
        const response = await fetch("/data/message.json");
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const data = await response.json();
        if (typeof data.message !== "string") throw new TypeError("Missing message");
        messageOutput.textContent = data.message;
    } catch (error) {
        messageOutput.textContent = `Could not load message: ${error.message}`;
    }
}

showServerMessage();
~~~

| Previous | Next |
| --- | --- |
| [Convert JavaScript Values to JSON Text](169-convert-javascript-values-to-json-text.md) | [Display JSON Data in a Page](171-display-json-data-in-a-page.md) |
## References

- [Using Fetch: making requests](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#making_a_request)
