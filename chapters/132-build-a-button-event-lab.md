# Chapter 132 - Build a Button Event Lab

| Previous | Next |
| --- | --- |
| [Build a Click Counter](131-build-a-click-counter.md) | [Build a Personal Task List](133-build-a-personal-task-list.md) |

Build an event lab that responds to clicks, keyboard input, and form submission. The project practices `addEventListener()`, the event object, event delegation, and accessible status updates.

## Complete working example

Save this as `index.html` and open it in a browser.

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Button Event Lab</title>
</head>
<body>
    <main>
        <h1>Button Event Lab</h1>
        <form id="event-form">
            <label for="event-name">Add an event note</label>
            <input id="event-name" name="eventName" required maxlength="60">
            <button type="submit">Add note</button>
        </form>
        <p id="status" aria-live="polite">No notes yet.</p>
        <ul id="event-list"></ul>
        <button id="clear-list" type="button">Clear notes</button>
    </main>
    <script>
        const form = document.querySelector("#event-form");
        const nameInput = document.querySelector("#event-name");
        const eventList = document.querySelector("#event-list");
        const status = document.querySelector("#status");
        const clearButton = document.querySelector("#clear-list");

        form.addEventListener("submit", (event) => {
            event.preventDefault();

            const note = nameInput.value.trim();
            if (!note) {
                status.textContent = "Write a note before adding it.";
                nameInput.focus();
                return;
            }

            const item = document.createElement("li");
            item.textContent = note;
            item.dataset.note = "true";
            eventList.append(item);
            status.textContent = `Added: ${note}`;
            form.reset();
            nameInput.focus();
        });

        eventList.addEventListener("click", (event) => {
            if (event.target.matches("li[data-note]")) {
                status.textContent = `Selected: ${event.target.textContent}`;
            }
        });

        clearButton.addEventListener("click", () => {
            eventList.replaceChildren();
            status.textContent = "Notes cleared.";
        });
    </script>
</body>
</html>
~~~

The form's `submit` event works for both clicking the button and pressing Enter. `preventDefault()` stops a normal page navigation. The list has one click listener that handles current and future list items. This pattern is called event delegation.

## Understand the event object

The callback receives an event object. `event.target` identifies the element that originated the event. `event.currentTarget` identifies the element where the listener is registered. They can differ when a parent handles clicks from child elements.

## Exercises with answers

1. **Why call `preventDefault()` when handling the form submission?**

   It prevents the browser's default form navigation so the page can handle the data in JavaScript.

2. **Which property identifies the element that the listener is attached to?**

   `event.currentTarget`.

3. **Why can one listener on the list handle clicks on items added later?**

   The click bubbles from each item to the list, where the delegated listener checks the event target.

### Coding challenge with solution

Add a delegated double-click handler that removes a note.

~~~js
eventList.addEventListener("dblclick", (event) => {
    if (event.target.matches("li[data-note]")) {
        const removedText = event.target.textContent;
        event.target.remove();
        status.textContent = `Removed: ${removedText}`;
    }
});
~~~

Add this listener beside the existing delegated click listener.

| Previous | Next |
| --- | --- |
| [Build a Click Counter](131-build-a-click-counter.md) | [Build a Personal Task List](133-build-a-personal-task-list.md) |
## References

- [Event reference](https://developer.mozilla.org/en-US/docs/Web/Events)
