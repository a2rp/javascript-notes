# Chapter 158 - Read Screen Information

| Previous | Next |
| --- | --- |
| [Understand the Browser Window](157-understand-the-browser-window.md) | [Read and Change the Page URL](159-read-and-change-the-page-url.md) |

The `window.screen` object exposes information about the display screen. Screen dimensions describe the device display, while `window.innerWidth` and `window.innerHeight` describe the page viewport. For responsive layout, use CSS media queries and viewport dimensions rather than assuming a screen size.

## Screen properties

- `screen.width` and `screen.height` report the screen dimensions in CSS pixels.
- `screen.availWidth` and `screen.availHeight` report the usable area after operating system interface regions.
- `screen.colorDepth` reports the number of bits used for a color value.
- `screen.pixelDepth` reports screen pixel depth and often matches color depth.

~~~js
const screenInfo = {
    width: screen.width,
    height: screen.height,
    availableWidth: screen.availWidth,
    availableHeight: screen.availHeight,
    colorDepth: screen.colorDepth,
};

console.table(screenInfo);
~~~

These values can vary with zoom, device settings, virtual screens, and browser behavior. Avoid collecting or transmitting them unless a clear feature needs them. They are not a substitute for responsive CSS.

## Viewport versus screen

~~~js
console.log(`Screen width: ${screen.width}`);
console.log(`Viewport width: ${window.innerWidth}`);
~~~

The screen may be much wider than a browser window or a mobile viewport. Use `matchMedia()` to check a CSS media condition when JavaScript behavior truly depends on it.

~~~js
const compactLayout = window.matchMedia("(max-width: 40rem)");
console.log(compactLayout.matches);
~~~

## Exercises with answers

1. **Which object describes the display screen?** `window.screen`, also available as `screen`.
2. **How is the viewport different from the screen?** The viewport is the visible page area; the screen is the display area.
3. **What should usually handle responsive layout?** CSS media queries and flexible layout rules.

### Coding challenge with solution

Show both display and viewport dimensions without confusing the two.

~~~html
<dl id="display-details"></dl>
~~~

~~~js
const displayDetails = document.querySelector("#display-details");
const details = [
    ["Screen", `${screen.width} x ${screen.height}`],
    ["Viewport", `${window.innerWidth} x ${window.innerHeight}`],
];

for (const [label, value] of details) {
    const term = document.createElement("dt");
    const description = document.createElement("dd");
    term.textContent = label;
    description.textContent = value;
    displayDetails.append(term, description);
}
~~~

| Previous | Next |
| --- | --- |
| [Understand the Browser Window](157-understand-the-browser-window.md) | [Read and Change the Page URL](159-read-and-change-the-page-url.md) |
## References

- [Screen interface](https://developer.mozilla.org/en-US/docs/Web/API/Screen)
