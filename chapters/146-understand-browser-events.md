# Chapter 146 - Understand Browser Events

| Previous | Next |
| --- | --- |
| [Use Common DOM Element Properties and Methods](145-use-common-dom-element-properties-and-methods.md) | [Respond to Mouse Events](147-respond-to-mouse-events.md) |

An event is something that happens in a page, such as a click, a key press, a form submission, or a resource finishing its load. JavaScript can listen and respond.

## Event handlers

An event handler is a function that runs for an event. Prefer JavaScript listeners over inline HTML attributes so structure and behavior stay separate.

~~~html
<button id="show-message">Show message</button>
<p id="message" aria-live="polite"></p>
~~~

~~~js
const button = document.querySelector("#show-message");
const message = document.querySelector("#message");

button.addEventListener("click", () => {
    message.textContent = "The button was clicked.";
});
~~~

## Event object

The browser passes an event object to the listener. Its `type` tells which event occurred, `target` identifies the originating element, and `currentTarget` is the element whose listener is currently running.

~~~js
document.querySelector("#show-message").addEventListener("click", (event) => {
    console.log(event.type); // "click"
    console.log(event.currentTarget.id); // "show-message"
});
~~~

## Common event groups

- Pointer and mouse events include `click`, `mouseenter`, and `mouseleave`.
- Keyboard events include `keydown` and `keyup`.
- Form events include `input`, `change`, and `submit`.
- Resource events include `load` and `error`.
- Window events include `resize` and `scroll`.

Use an event that describes the action you need. Avoid relying on a mouse-only interaction where a semantic button or form control gives keyboard access too.

## Stop default behavior and propagation

`preventDefault()` cancels a browser's default action when cancellation is allowed, such as a form navigating away on submit. `stopPropagation()` prevents the event from continuing through ancestors. Use both only when the interface needs that behavior.

~~~js
document.querySelector("#signup").addEventListener("submit", (event) => {
    event.preventDefault();
    console.log("Handle the form without navigating away.");
});
~~~

## Exercises with answers

1. **What is an event handler?** A function that runs in response to an event.
2. **Which property identifies the element with the running listener?** `event.currentTarget`.
3. **How do you cancel a form's normal submission?** Call `event.preventDefault()` inside its `submit` listener.

### Coding challenge with solution

Make a button update an announcement when clicked.

~~~html
<button id="announce">Announce</button>
<p id="announcement" aria-live="polite"></p>
~~~

~~~js
const announceButton = document.querySelector("#announce");
const announcement = document.querySelector("#announcement");

announceButton.addEventListener("click", (event) => {
    announcement.textContent = `Handled a ${event.type} event.`;
});
~~~

| Previous | Next |
| --- | --- |
| [Use Common DOM Element Properties and Methods](145-use-common-dom-element-properties-and-methods.md) | [Respond to Mouse Events](147-respond-to-mouse-events.md) |
## References

- [Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)
