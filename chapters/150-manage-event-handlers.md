# Chapter 150 - Manage Event Handlers

| Previous | Next |
| --- | --- |
| [Respond to Page Load Events](149-respond-to-page-load-events.md) | [Connect DOM Events to Elements](151-connect-dom-events-to-elements.md) |

An event handler connects an event to code. You can put event code in HTML attributes, assign an `on...` property, or use `addEventListener()`. Listeners are generally easier to maintain because they keep behavior in JavaScript and allow several handlers for the same event.

## Event attributes and properties

Inline handler attributes mix behavior into markup and make larger interfaces difficult to maintain. Assigning a property is concise, but a later assignment replaces the earlier handler.

~~~js
const button = document.querySelector("#save");
button.onclick = () => console.log("First handler");
button.onclick = () => console.log("Replaces the first handler");
~~~

## Listeners and removal

`addEventListener()` accepts an event name without the `on` prefix. Keep a named function reference when you may need to remove it.

~~~js
function showSavedMessage() {
    console.log("Saved");
}

button.addEventListener("click", showSavedMessage);
button.removeEventListener("click", showSavedMessage);
~~~

An anonymous function cannot be removed later by writing an identical new function because each function is a different value.

## Event flow

An event can travel from the document toward the target during capture, reach the target, then bubble toward ancestors. Most listeners use bubbling. `event.target` is where the event began, while `event.currentTarget` owns the current listener. `stopPropagation()` halts travel; `preventDefault()` cancels a default action when allowed. They do different jobs.

~~~js
document.querySelector("#signup").addEventListener("submit", (event) => {
    event.preventDefault();
    console.log("Validated form submission");
});
~~~

## Exercises with answers

1. **Does assigning `element.onclick` repeatedly preserve every handler?** No. Each assignment replaces the previous property handler.
2. **What must be retained to remove a listener later?** The same event type and function reference, plus the same capture setting if used.
3. **What is the difference between `preventDefault()` and `stopPropagation()`?** One cancels a browser action; the other stops the event from traveling to other ancestors.

### Coding challenge with solution

Add and then remove a button click handler.

~~~js
const toggleButton = document.querySelector("#toggle-listener");
const output = document.querySelector("#output");

function reportClick() {
    output.textContent = "Listener is active.";
}

toggleButton.addEventListener("click", reportClick);
// Later, when no longer needed:
toggleButton.removeEventListener("click", reportClick);
~~~

| Previous | Next |
| --- | --- |
| [Respond to Page Load Events](149-respond-to-page-load-events.md) | [Connect DOM Events to Elements](151-connect-dom-events-to-elements.md) |
## References

- [EventTarget.addEventListener()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
