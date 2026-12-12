| [Previous: Draw Data with Browser Graphics](255-draw-data-with-browser-graphics.md) | [Next: Build an Interactive Plot with Plotly](257-build-an-interactive-plot-with-plotly.md) |
| --- | ---: |

# 256 - Draw with the Canvas API

**Course section:** Browser graphics and data visualization  
**Prerequisites:** Chapter 256 and basic DOM selection.  
**Core idea:** Canvas provides a drawing surface whose pixels are updated through a 2D rendering context.

## Add a canvas

~~~html
<canvas id="chart" width="480" height="240">
    A simple chart of weekly steps.
</canvas>
~~~

Canvas width and height attributes set its drawing resolution. CSS can scale its display size, but stretching it may blur the result. Include fallback content or another text description.

## Draw shapes

~~~js
const canvas = document.querySelector("#chart");
const context = canvas.getContext("2d");

context.fillStyle = "#4c78a8";
context.fillRect(30, 40, 120, 80);
context.beginPath();
context.moveTo(200, 160);
context.lineTo(280, 50);
context.lineTo(360, 160);
context.closePath();
context.stroke();
~~~

The 2D context also supports paths, text, images, transforms, clipping, and compositing.

## Draw a data bar

~~~js
function drawBar(context, x, baseline, width, value, color) {
    context.fillStyle = color;
    context.fillRect(x, baseline - value, width, value);
}
~~~

For responsive or high-density screens, resize the backing canvas carefully and redraw after size changes. Canvas does not create a separate DOM node for every shape.

## Solved review

1. **How do you access Canvas 2D drawing methods?** Call `canvas.getContext("2d")`.
2. **What does `fillRect(x, y, width, height)` draw?** A filled rectangle at the given coordinates.
3. **Can assistive technology inspect individual drawn shapes as HTML elements?** No, provide equivalent text or semantic content separately.

## Solved exercise

Draw a green square on a canvas:

~~~js
const context = document.querySelector("canvas").getContext("2d");
context.fillStyle = "green";
context.fillRect(10, 10, 40, 40);
~~~

The square is 40 pixels wide and high at the canvas origin offset.

## Solved coding challenge

Draw three bars from an array of values:

~~~js
const canvas = document.querySelector("#chart");
const context = canvas.getContext("2d");
const values = [45, 80, 60];

values.forEach((value, index) => {
    context.fillStyle = "#7393b3";
    context.fillRect(30 + index * 60, 140 - value, 36, value);
});
~~~

The bars use a common baseline and scale so their heights can be compared.

| [Previous: Draw Data with Browser Graphics](255-draw-data-with-browser-graphics.md) | [Next: Build an Interactive Plot with Plotly](257-build-an-interactive-plot-with-plotly.md) |
| --- | ---: |
## References

- [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
