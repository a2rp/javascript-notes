# Chapter 159 - Read and Change the Page URL

| Previous | Next |
| --- | --- |
| [Read Screen Information](158-read-screen-information.md) | [Work with Browser Session History](160-work-with-browser-session-history.md) |

The `location` object represents the current page URL and provides methods for navigating. Use the `URL` and `URLSearchParams` APIs to inspect or construct query strings safely.

## Read URL parts

- `location.href` is the full URL.
- `location.origin` is the scheme, host, and port.
- `location.hostname` is the host name.
- `location.pathname` is the path.
- `location.search` is the query string.
- `location.hash` is the fragment, including `#`.

~~~js
const currentUrl = new URL(window.location.href);
console.log(currentUrl.origin);
console.log(currentUrl.pathname);
console.log(currentUrl.searchParams.get("page"));
~~~

## Navigate

`location.assign(url)` loads a new document and leaves the current page in session history. `location.replace(url)` navigates without keeping the current entry. Setting `location.href` also navigates.

~~~js
document.querySelector("#open-help").addEventListener("click", () => {
    window.location.assign("/help");
});
~~~

Only navigate to trusted or validated destinations. Avoid building redirect destinations directly from arbitrary user input.

## Change a query string

~~~js
const nextUrl = new URL(window.location.href);
nextUrl.searchParams.set("view", "compact");
console.log(nextUrl.toString());
// window.location.assign(nextUrl);
~~~

Changing the current URL by navigating reloads the page. To update a single-page interface without a full navigation, use the History API covered next.

## Exercises with answers

1. **Which property returns the query string?** `location.search`.
2. **Which API can read a parameter by name?** `URLSearchParams`, such as `new URL(location.href).searchParams.get("page")`.
3. **How does `replace()` differ from `assign()`?** `replace()` does not retain the current entry as a back-button destination.

### Coding challenge with solution

Read the `topic` query parameter and display it as plain text.

~~~html
<p id="topic-name">No topic selected.</p>
~~~

~~~js
const topicName = document.querySelector("#topic-name");
const pageUrl = new URL(window.location.href);
const topic = pageUrl.searchParams.get("topic");

if (topic) topicName.textContent = `Selected topic: ${topic}`;
~~~

| Previous | Next |
| --- | --- |
| [Read Screen Information](158-read-screen-information.md) | [Work with Browser Session History](160-work-with-browser-session-history.md) |
## References

- [URL](https://developer.mozilla.org/en-US/docs/Web/API/URL)
