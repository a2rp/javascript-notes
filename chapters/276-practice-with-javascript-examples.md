| [Previous: Understand JSONP](275-understand-jsonp.md) | [Next: Format Values for Locales with Intl](277-format-values-for-locales-with-intl.md) |
| --- | ---: |

# 276 - Practice with JavaScript Examples

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapters 261 to 275.  
**Core idea:** Small complete examples help connect JavaScript values, functions, events, requests, and DOM updates.

## Example: filter an array

~~~js
const lessons = [
    { title: "Requests", complete: true },
    { title: "jQuery", complete: false },
];

const finishedTitles = lessons
    .filter((lesson) => lesson.complete)
    .map((lesson) => lesson.title);
console.log(finishedTitles);
~~~

## Example: respond to a form

~~~js
document.querySelector("#search-form").addEventListener("submit", (event) => {
    event.preventDefault();
    const query = new FormData(event.currentTarget).get("query").trim();
    document.querySelector("#search-status").textContent = query
        ? `Ready to search for ${query}`
        : "Enter a search term.";
});
~~~

## Example: request JSON with loading and error states

~~~js
async function loadTip() {
    const output = document.querySelector("#tip");
    output.textContent = "Loading...";
    try {
        const response = await fetch("/api/tip");
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const data = await response.json();
        output.textContent = data.tip;
    } catch {
        output.textContent = "A tip is not available right now.";
    }
}
~~~

These examples combine familiar language features with browser APIs. Keep each function focused and handle the empty and failure cases that users can encounter.

## Solved review

1. **Why call `preventDefault` in the form example?** To stop the browser's normal form navigation while custom behavior runs.
2. **Why check `response.ok` before parsing?** Fetch resolves for HTTP errors too, so the status must be checked explicitly.
3. **Which DOM property safely displays a server-provided string?** `textContent`.

## Solved exercise

Count incomplete lessons:

~~~js
const incompleteCount = lessons.filter((lesson) => !lesson.complete).length;
console.log(incompleteCount);
~~~

There is one incomplete lesson.

## Solved coding challenge

Create a function that loads tasks and displays either their titles or an empty state:

~~~js
async function renderTasks() {
    const output = document.querySelector("#tasks");
    output.replaceChildren();

    try {
        const response = await fetch("/api/tasks");
        if (!response.ok) throw new Error("Tasks request failed");
        const tasks = await response.json();

        if (tasks.length === 0) {
            output.textContent = "No tasks yet.";
            return;
        }

        for (const task of tasks) {
            const item = document.createElement("li");
            item.textContent = task.title;
            output.append(item);
        }
    } catch {
        output.textContent = "Tasks could not be loaded.";
    }
}
~~~

The function creates elements safely and handles success, empty data, and request failure.

| [Previous: Understand JSONP](275-understand-jsonp.md) | [Next: Format Values for Locales with Intl](277-format-values-for-locales-with-intl.md) |
| --- | ---: |
## References

- [JavaScript guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
