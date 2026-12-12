# Chapter 160 - Work with Browser Session History

| Previous | Next |
| --- | --- |
| [Read and Change the Page URL](159-read-and-change-the-page-url.md) | [Read Browser Capabilities](161-read-browser-capabilities.md) |

The History API works with the current tab's session history. It lets a page navigate backward and forward or add same-origin entries for client-side navigation. For privacy, scripts cannot read the full list of visited URLs.

## Move through history

~~~js
history.back();       // Like the Back button
history.forward();    // Like the Forward button
history.go(-2);       // Move two entries backward
console.log(history.length);
~~~

`history.length` is a count, not a way to inspect the entries. The browser may have entries from before the current site.

## Add an entry without reloading

`pushState(state, unused, url)` adds an entry. The optional URL must be same-origin. `replaceState()` updates the current entry instead. Neither method itself fires `popstate`; that event fires when the user traverses to another entry.

~~~js
function showSection(section) {
    const url = new URL(location.href);
    url.searchParams.set("section", section);
    history.pushState({ section }, "", url);
    renderSection(section);
}

window.addEventListener("popstate", (event) => {
    renderSection(event.state?.section ?? "home");
});
~~~

When using this approach, render the initial URL too and keep the address, visible content, and history state in sync. The server should also handle direct requests to supported URLs.

## Exercises with answers

1. **Can JavaScript list every URL in browser history?** No, browser privacy restrictions prevent this.
2. **Which method adds a history entry?** `history.pushState()`.
3. **Does calling `pushState()` fire `popstate` immediately?** No. Traversing to an entry fires it.

### Coding challenge with solution

Create a tiny in-page section switcher with a URL query and Back button support.

~~~html
<button data-section="home">Home</button>
<button data-section="about">About</button>
<p id="section-content"></p>
~~~

~~~js
const sectionContent = document.querySelector("#section-content");

function renderSection(section) {
    sectionContent.textContent = section === "about" ? "About this page." : "Welcome home.";
}

document.querySelectorAll("button[data-section]").forEach((button) => {
    button.addEventListener("click", () => {
        const section = button.dataset.section;
        const url = new URL(location.href);
        url.searchParams.set("section", section);
        history.pushState({ section }, "", url);
        renderSection(section);
    });
});

window.addEventListener("popstate", (event) => renderSection(event.state?.section ?? "home"));
const initialSection = new URL(location.href).searchParams.get("section") ?? "home";
renderSection(initialSection);
~~~

| Previous | Next |
| --- | --- |
| [Read and Change the Page URL](159-read-and-change-the-page-url.md) | [Read Browser Capabilities](161-read-browser-capabilities.md) |
## References

- [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API)
