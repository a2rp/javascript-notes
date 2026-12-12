# Chapter 152 - Handle Events with addEventListener

| Previous | Next |
| --- | --- |
| [Connect DOM Events to Elements](151-connect-dom-events-to-elements.md) | [Build with HTML First](153-build-with-html-first.md) |

`addEventListener()` registers a function for an event without replacing other listeners. Its common form is `element.addEventListener(type, listener, options)`.

## Register and remove

~~~js
const refreshButton = document.querySelector("#refresh");

function refresh() {
    console.log("Refresh requested");
}

refreshButton.addEventListener("click", refresh);
// Reuse the same function reference to remove it:
refreshButton.removeEventListener("click", refresh);
~~~

The event type is written without `on`, such as `click` rather than `onclick`. A listener can be a named function or an inline callback. Prefer a named function when you need to remove it or reuse it.

## Listener options

- `{ once: true }` removes the listener after its first call.
- `{ capture: true }` runs during capture instead of the default bubbling phase.
- `{ passive: true }` promises not to call `preventDefault()`, useful for certain scroll and touch listeners.

~~~js
document.querySelector("#hint").addEventListener("click", showHint, { once: true });
~~~

## Event delegation

Because events bubble, one listener on a stable parent can handle actions from many children. Check `target.closest()` and ensure the match belongs to the parent.

~~~js
const list = document.querySelector("#items");
list.addEventListener("click", (event) => {
    const removeButton = event.target.closest("button[data-action='remove']");
    if (!removeButton || !list.contains(removeButton)) return;
    removeButton.closest("li")?.remove();
});
~~~

## Exercises with answers

1. **Should the event type passed to `addEventListener` include `on`?** No. Use `click`, not `onclick`.
2. **What does `{ once: true }` do?** It removes that listener after its first invocation.
3. **Why can a list use one delegated click listener?** Click events bubble from child buttons to the list parent.

### Coding challenge with solution

Use one list listener to mark any task button as complete.

~~~html
<ul id="tasks">
    <li><span>Read a chapter</span> <button data-action="complete">Complete</button></li>
    <li><span>Try an example</span> <button data-action="complete">Complete</button></li>
</ul>
~~~

~~~js
const tasks = document.querySelector("#tasks");

tasks.addEventListener("click", (event) => {
    const button = event.target.closest("button[data-action='complete']");
    if (!button || !tasks.contains(button)) return;
    const task = button.closest("li");
    task.classList.toggle("is-complete");
    button.textContent = task.classList.contains("is-complete") ? "Completed" : "Complete";
});
~~~

| Previous | Next |
| --- | --- |
| [Connect DOM Events to Elements](151-connect-dom-events-to-elements.md) | [Build with HTML First](153-build-with-html-first.md) |
## References

- [EventTarget.addEventListener()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
