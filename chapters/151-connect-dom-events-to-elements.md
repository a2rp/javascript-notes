# Chapter 151 - Connect DOM Events to Elements

| Previous | Next |
| --- | --- |
| [Manage Event Handlers](150-manage-event-handlers.md) | [Handle Events with addEventListener](152-handle-events-with-add-event-listener.md) |

DOM events connect a user or browser action to an element. Attach the listener to the element whose job matches the action, and use semantic controls so keyboard and assistive technology users can interact too.

## Input events

`input` fires as a text value changes. `change` fires when a value is committed, such as choosing a select option or leaving a text field after editing. `focus` and `blur` describe focus entering and leaving a control.

~~~js
const nameField = document.querySelector("#name");
const preview = document.querySelector("#preview");

nameField.addEventListener("input", () => {
    preview.textContent = nameField.value.trim() || "Your name appears here.";
});
~~~

## Forms

Listen for `submit` on the form, not only `click` on its submit button. This covers Enter submission and other submit methods.

~~~js
const form = document.querySelector("#contact-form");
form.addEventListener("submit", (event) => {
    event.preventDefault();
    const data = new FormData(form);
    console.log(data.get("email"));
});
~~~

## Focus and browser events

~~~js
const field = document.querySelector("#email");
field.addEventListener("focus", () => field.classList.add("is-focused"));
field.addEventListener("blur", () => field.classList.remove("is-focused"));

window.addEventListener("resize", () => {
    console.log(`Viewport width: ${window.innerWidth}`);
});
~~~

Use CSS for presentation such as focus styling when possible. Do not remove the visible focus indicator without an accessible replacement.

## Exercises with answers

1. **Which event is useful for live text input?** `input`.
2. **Where should a form submission listener be attached?** To the `<form>` element.
3. **Which event fires when a control receives keyboard focus?** `focus`.

### Coding challenge with solution

Show the number of characters while a visitor types into a message field.

~~~html
<label for="message">Message</label>
<textarea id="message" maxlength="120"></textarea>
<p id="count" aria-live="polite">0 of 120 characters</p>
~~~

~~~js
const messageField = document.querySelector("#message");
const count = document.querySelector("#count");

messageField.addEventListener("input", () => {
    count.textContent = `${messageField.value.length} of 120 characters`;
});
~~~

| Previous | Next |
| --- | --- |
| [Manage Event Handlers](150-manage-event-handlers.md) | [Handle Events with addEventListener](152-handle-events-with-add-event-listener.md) |
## References

- [EventTarget.addEventListener()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
