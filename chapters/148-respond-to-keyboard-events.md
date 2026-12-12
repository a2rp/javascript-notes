# Chapter 148 - Respond to Keyboard Events

| Previous | Next |
| --- | --- |
| [Respond to Mouse Events](147-respond-to-mouse-events.md) | [Respond to Page Load Events](149-respond-to-page-load-events.md) |

Keyboard events let an interface respond when a focused element receives a key. Use `keydown` for a key being pressed and `keyup` for its release. The old `keypress` event is deprecated.

## `key` and `code`

`event.key` describes the produced key value and can reflect keyboard layout or modifiers. `event.code` describes a physical key position. For text or commands, `key` is usually the useful choice.

~~~js
const search = document.querySelector("#search");
search.addEventListener("keydown", (event) => {
    if (event.key === "Enter") {
        console.log(`Search for: ${search.value}`);
    }
});
~~~

Modifier properties include `ctrlKey`, `shiftKey`, `altKey`, and `metaKey`.

~~~js
document.addEventListener("keydown", (event) => {
    if ((event.ctrlKey || event.metaKey) && event.key.toLowerCase() === "s") {
        event.preventDefault();
        console.log("Save shortcut requested");
    }
});
~~~

Do not override common browser or assistive technology shortcuts without a strong reason. Native buttons already respond to keyboard activation. Use `keydown` for custom keyboard controls only when needed.

## Exercises with answers

1. **Which event runs when a key is pressed?** `keydown`.
2. **Which property gives the user-facing key value?** `event.key`.
3. **How can code detect Ctrl or Command?** Check `event.ctrlKey || event.metaKey`.

### Coding challenge with solution

Let the user submit a search by pressing Enter in a text field.

~~~html
<label for="query">Search</label>
<input id="query" type="search">
<p id="search-status" aria-live="polite"></p>
~~~

~~~js
const query = document.querySelector("#query");
const searchStatus = document.querySelector("#search-status");

query.addEventListener("keydown", (event) => {
    if (event.key !== "Enter") return;
    searchStatus.textContent = query.value.trim()
        ? `Searching for ${query.value.trim()}`
        : "Enter a search term first.";
});
~~~

| Previous | Next |
| --- | --- |
| [Respond to Mouse Events](147-respond-to-mouse-events.md) | [Respond to Page Load Events](149-respond-to-page-load-events.md) |
## References

- [Keyboard events](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent)
