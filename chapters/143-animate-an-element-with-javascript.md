# Chapter 143 - Animate an Element with JavaScript

| Previous | Next |
| --- | --- |
| [Validate Form Values with JavaScript](142-validate-form-values-with-javascript.md) | [Read the Browser Document Object](144-read-the-browser-document-object.md) |

An animation changes a visual property over time. JavaScript can coordinate the change, while CSS and the Web Animations API often provide smoother ways to animate visual states.

## Prepare a movable element

~~~html
<button id="move-button" type="button">Move box</button>
<div class="track">
    <div id="moving-box" class="box" aria-label="Moving box"></div>
</div>
~~~

~~~css
.track { border: 1px solid #888; max-width: 24rem; padding: 0.5rem; }
.box { background: #176b87; height: 3rem; width: 3rem; }
~~~

## Animate with requestAnimationFrame

`requestAnimationFrame()` asks the browser to run a callback before its next repaint. The timestamp helps calculate progress by elapsed time, so the animation does not depend on a fixed frame rate.

~~~js
const moveButton = document.querySelector("#move-button");
const movingBox = document.querySelector("#moving-box");
let animationId = null;

moveButton.addEventListener("click", () => {
    if (animationId !== null) cancelAnimationFrame(animationId);

    const start = performance.now();
    const duration = 700;
    const distance = 280;

    function frame(now) {
        const progress = Math.min((now - start) / duration, 1);
        movingBox.style.transform = `translateX(${distance * progress}px)`;

        if (progress < 1) {
            animationId = requestAnimationFrame(frame);
        } else {
            animationId = null;
        }
    }

    animationId = requestAnimationFrame(frame);
});
~~~

The transform moves the box without changing document flow. The click handler cancels an earlier run before starting a new one.

## Use CSS for simple transitions

For a simple state change, a CSS transition can be shorter and easier to maintain.

~~~css
.box { transition: transform 700ms ease; }
.box.is-moved { transform: translateX(280px); }
~~~

~~~js
movingBox.classList.toggle("is-moved");
~~~

Consider the user's reduced-motion preference for non-essential animation:

~~~css
@media (prefers-reduced-motion: reduce) {
    .box { transition-duration: 0.01ms; }
}
~~~

## Timers are not exact clocks

`setInterval()` and `setTimeout()` schedule callbacks, but browsers may delay them. Do not assume a timer will run at an exact interval. For visual animation, use CSS animation, the Web Animations API, or `requestAnimationFrame()`.

## Exercises with answers

1. **Why use the timestamp with `requestAnimationFrame()`?**

   It lets the animation calculate progress from elapsed time rather than assuming every frame has an exact duration.

2. **Which CSS property is useful for moving an element without changing layout flow?**

   `transform`.

3. **What does `cancelAnimationFrame()` do?**

   It cancels a previously scheduled animation callback.

### Coding challenge with solution

Make the box slide to the left when it is already on the right and return to its starting point. Use a CSS state class.

~~~css
.box { transition: transform 500ms ease; }
.box.is-moved { transform: translateX(12rem); }
~~~

~~~js
moveButton.addEventListener("click", () => {
    movingBox.classList.toggle("is-moved");
});
~~~

The same toggle alternates between the starting and moved positions. Keep only one click listener for the chosen animation approach.

| Previous | Next |
| --- | --- |
| [Validate Form Values with JavaScript](142-validate-form-values-with-javascript.md) | [Read the Browser Document Object](144-read-the-browser-document-object.md) |
## References

- [Web Animations API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API)
