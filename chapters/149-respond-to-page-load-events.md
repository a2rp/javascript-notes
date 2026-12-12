# Chapter 149 - Respond to Page Load Events

| Previous | Next |
| --- | --- |
| [Respond to Keyboard Events](148-respond-to-keyboard-events.md) | [Manage Event Handlers](150-manage-event-handlers.md) |

Page initialization depends on when the needed content is ready. `DOMContentLoaded` fires after the browser parses HTML and builds the DOM. The window `load` event waits for dependent resources such as images and stylesheets too.

## Initialize when HTML is ready

Put a script with `defer` in the document head to run it after parsing, or listen for `DOMContentLoaded` when initialization timing needs to be explicit.

~~~html
<script src="app.js" defer></script>
~~~

~~~js
document.addEventListener("DOMContentLoaded", () => {
    const status = document.querySelector("#status");
    status.textContent = "The document is ready.";
});
~~~

If a deferred script executes after parsing already completed, it can initialize immediately by checking `document.readyState`.

~~~js
function initializePage() {
    document.querySelector("#status").textContent = "Ready";
}

if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", initializePage, { once: true });
} else {
    initializePage();
}
~~~

## Wait for resources

Use `load` when code needs loaded resource dimensions. Individual images also emit `load` and `error`.

~~~js
const image = document.querySelector("#portrait");
image.addEventListener("load", () => {
    console.log(`Image width: ${image.naturalWidth}`);
}, { once: true });
image.addEventListener("error", () => {
    console.log("The image could not be loaded.");
}, { once: true });
~~~

## Exercises with answers

1. **When is the DOM ready event fired?** After HTML parsing and DOM construction, before all resources must be loaded.
2. **Which event waits for page resources such as images?** The window `load` event.
3. **What does a script's `defer` attribute do?** It lets HTML parsing continue and runs the script after parsing, in document order.

### Coding challenge with solution

Display a page-ready message without relying on an inline handler.

~~~html
<p id="status" aria-live="polite">Preparing page...</p>
~~~

~~~js
function showReady() {
    document.querySelector("#status").textContent = "Page is ready.";
}

if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", showReady, { once: true });
} else {
    showReady();
}
~~~

| Previous | Next |
| --- | --- |
| [Respond to Keyboard Events](148-respond-to-keyboard-events.md) | [Manage Event Handlers](150-manage-event-handlers.md) |
## References

- [DOMContentLoaded event](https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event)
