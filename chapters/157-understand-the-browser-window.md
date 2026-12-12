# Chapter 157 - Understand the Browser Window

| Previous | Next |
| --- | --- |
| [Style the Enhanced Page with CSS](156-style-the-enhanced-page-with-css.md) | [Read Screen Information](158-read-screen-information.md) |

The Browser Object Model gives JavaScript access to browser features through objects such as `window`, `location`, `history`, and `navigator`. The `window` object represents the current browsing context. In browser scripts, global functions and `document` are available through it.

## The window and the document

`window.document` and `document` refer to the same document. Window properties such as `innerWidth` and `innerHeight` describe the viewport content area in CSS pixels.

~~~js
console.log(window.document === document); // true
console.log(`Viewport: ${window.innerWidth} x ${window.innerHeight}`);
~~~

Listen for changes instead of reading once when the page can resize.

~~~js
window.addEventListener("resize", () => {
    console.log(`New viewport width: ${window.innerWidth}`);
});
~~~

## Timers and dialogs

~~~js
const timeoutId = window.setTimeout(() => {
    console.log("One delayed task");
}, 500);

window.clearTimeout(timeoutId);
~~~

`setInterval()` repeats until cleared. Modal functions such as `alert()`, `confirm()`, and `prompt()` are simple but block interaction and provide limited design control. Prefer an accessible page dialog for regular product flows.

## Opening windows

Browsers commonly allow `window.open()` only in response to a user action. Popup blockers can deny it, so the return value may be `null`. `close()`, `moveTo()`, and `resizeTo()` are restricted and usually apply only to script-opened windows.

~~~js
const helpLink = document.querySelector("#help");
helpLink.addEventListener("click", () => {
    const helpWindow = window.open("/help", "help-window", "width=600,height=500");
    if (!helpWindow) console.log("The browser blocked the popup.");
});
~~~

## Exercises with answers

1. **What does `window` represent?** The current browser browsing context.
2. **What do `innerWidth` and `innerHeight` measure?** The viewport's inner dimensions in CSS pixels.
3. **Why can `window.open()` return `null`?** The browser may block the popup.

### Coding challenge with solution

Display the viewport dimensions and keep them current after resizing.

~~~html
<p id="viewport-size" aria-live="polite"></p>
~~~

~~~js
const viewportSize = document.querySelector("#viewport-size");

function showViewportSize() {
    viewportSize.textContent = `${window.innerWidth} by ${window.innerHeight} CSS pixels`;
}

showViewportSize();
window.addEventListener("resize", showViewportSize);
~~~

| Previous | Next |
| --- | --- |
| [Style the Enhanced Page with CSS](156-style-the-enhanced-page-with-css.md) | [Read Screen Information](158-read-screen-information.md) |
## References

- [Window](https://developer.mozilla.org/en-US/docs/Web/API/Window)
