# Chapter 147 - Respond to Mouse Events

| Previous | Next |
| --- | --- |
| [Understand Browser Events](146-understand-browser-events.md) | [Respond to Keyboard Events](148-respond-to-keyboard-events.md) |

Mouse events describe pointer actions. Common events include `click`, `dblclick`, `mousedown`, `mouseup`, `mousemove`, `mouseenter`, and `mouseleave`.

## Click and pointer position

~~~js
const panel = document.querySelector("#panel");

panel.addEventListener("click", (event) => {
    console.log(`Viewport position: ${event.clientX}, ${event.clientY}`);
    console.log(`Clicked button number: ${event.button}`);
});
~~~

`clientX` and `clientY` are relative to the viewport. `pageX` and `pageY` include the page's scroll offset. Use `event.target` to find the clicked descendant and `event.currentTarget` for the listener element.

## Entering and leaving elements

`mouseenter` and `mouseleave` do not repeatedly fire while moving between an element's child elements. `mouseover` and `mouseout` can bubble and fire as the pointer crosses descendants.

~~~js
const card = document.querySelector(".card");
card.addEventListener("mouseenter", () => card.classList.add("is-hovered"));
card.addEventListener("mouseleave", () => card.classList.remove("is-hovered"));
~~~

For simple visual hover effects, CSS `:hover` is often enough. Keep essential actions available by keyboard and touch too. Pointer Events are useful when one interaction must handle mouse, pen, and touch.

## Avoid excessive movement work

`mousemove` may fire many times per second. Do minimal work in that handler, and do not update the page if the value did not change.

~~~js
const coordinates = document.querySelector("#coordinates");
document.addEventListener("mousemove", (event) => {
    coordinates.textContent = `${event.clientX}, ${event.clientY}`;
});
~~~

## Exercises with answers

1. **Which event happens after a normal pointer click?** `click`.
2. **Which coordinate pair is measured from the visible viewport?** `clientX` and `clientY`.
3. **Which event avoids repeated enter events from child elements?** `mouseenter`.

### Coding challenge with solution

Show the pointer position while it moves over a tracking area.

~~~html
<div id="tracking-area" tabindex="0">Move the pointer here</div>
<p id="position" aria-live="polite">No pointer movement yet.</p>
~~~

~~~js
const trackingArea = document.querySelector("#tracking-area");
const position = document.querySelector("#position");

trackingArea.addEventListener("mousemove", (event) => {
    position.textContent = `Pointer: ${event.clientX}, ${event.clientY}`;
});
~~~

| Previous | Next |
| --- | --- |
| [Understand Browser Events](146-understand-browser-events.md) | [Respond to Keyboard Events](148-respond-to-keyboard-events.md) |
## References

- [Mouse events](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent)
