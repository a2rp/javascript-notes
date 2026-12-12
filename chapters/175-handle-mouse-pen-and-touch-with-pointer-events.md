# Chapter 175 - Handle Mouse, Pen, and Touch with Pointer Events

| Previous | Next |
| --- | --- |
| [Request a Location with Geolocation](174-request-a-location-with-geolocation.md) | [Store Browser Data with Web Storage](176-store-browser-data-with-web-storage.md) |

Pointer Events provide one event model for mouse, pen, and touch input. Common events include `pointerdown`, `pointermove`, `pointerup`, `pointerenter`, `pointerleave`, and `pointercancel`.

## Read pointer information

Pointer events include mouse coordinates and properties such as `pointerType`, `pointerId`, `isPrimary`, and pressure.

~~~js
const pad = document.querySelector("#pad");
pad.addEventListener("pointerdown", (event) => {
    pad.textContent = `${event.pointerType} input started at ${event.clientX}, ${event.clientY}`;
});
~~~

## Keep receiving a drag

Pointer capture lets an element continue receiving pointer events when the pointer moves outside its bounds. Release capture when interaction ends. Handle `pointercancel` because the browser or operating system can interrupt input.

~~~js
const slider = document.querySelector("#slider-thumb");

slider.addEventListener("pointerdown", (event) => {
    slider.setPointerCapture(event.pointerId);
});

slider.addEventListener("pointermove", (event) => {
    if (!slider.hasPointerCapture(event.pointerId)) return;
    console.log(event.clientX);
});

slider.addEventListener("pointerup", (event) => slider.releasePointerCapture(event.pointerId));
slider.addEventListener("pointercancel", () => console.log("Pointer action canceled"));
~~~

For drawing or dragging, choose suitable CSS `touch-action` behavior so the browser knows which gestures it should handle. Do not confuse CSS `pointer-events` with the JavaScript Pointer Events API.

## Exercises with answers

1. **Which pointer property distinguishes touch, pen, and mouse?** `event.pointerType`.
2. **Why use pointer capture?** To keep receiving pointer events after the pointer leaves the element.
3. **What is `pointercancel` for?** It signals that the browser interrupted or canceled the pointer interaction.

### Coding challenge with solution

Make a simple drawing pad that tracks a pointer while pressed.

~~~js
const drawingPad = document.querySelector("#drawing-pad");
drawingPad.addEventListener("pointerdown", (event) => {
    drawingPad.setPointerCapture(event.pointerId);
    drawingPad.textContent = "Drawing...";
});
drawingPad.addEventListener("pointermove", (event) => {
    if (drawingPad.hasPointerCapture(event.pointerId)) {
        drawingPad.textContent = `Point: ${event.offsetX}, ${event.offsetY}`;
    }
});
drawingPad.addEventListener("pointerup", () => {
    drawingPad.textContent = "Pointer released.";
});
drawingPad.addEventListener("pointercancel", () => {
    drawingPad.textContent = "Drawing canceled.";
});
~~~

| Previous | Next |
| --- | --- |
| [Request a Location with Geolocation](174-request-a-location-with-geolocation.md) | [Store Browser Data with Web Storage](176-store-browser-data-with-web-storage.md) |
## References

- [Pointer Events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events)
