| [Previous: Display Data with Google Charts](259-display-data-with-google-charts.md) | [Next: Exchange Data with AJAX](261-exchange-data-with-ajax.md) |
| --- | ---: |

# 260 - Build Data Visualizations with D3

**Course section:** Browser graphics and data visualization  
**Prerequisites:** Chapters 251 and 255 to 259, plus JavaScript arrays and functions.  
**Core idea:** D3 binds data to selected DOM elements and helps create, update, and remove visual marks as the data changes.

## Select and append elements

~~~html
<svg id="bars" viewBox="0 0 360 180" role="img" aria-label="Scores by learner"></svg>
~~~

~~~js
const svg = d3.select("#bars");
svg.append("text")
    .attr("x", 12)
    .attr("y", 20)
    .text("Scores by learner");
~~~

D3 selections wrap matched elements and provide methods such as `attr`, `style`, `text`, `append`, and `remove`.

## Bind data to marks

~~~js
const scores = [35, 60, 48];

svg.selectAll("rect")
    .data(scores)
    .join("rect")
    .attr("x", (_, index) => 20 + index * 70)
    .attr("y", (score) => 150 - score)
    .attr("width", 44)
    .attr("height", (score) => score)
    .attr("fill", "#6687a8");
~~~

The `join` method creates marks for entering data, updates existing marks, and removes marks for data that no longer exists. Scale functions can map data values into screen coordinates for charts with varying ranges.

## Update after data changes

~~~js
function render(values) {
    svg.selectAll("circle")
        .data(values)
        .join("circle")
        .attr("cx", (_, index) => 24 + index * 40)
        .attr("cy", (value) => 140 - value)
        .attr("r", 6);
}

render([20, 45, 30]);
~~~

Keep the source data separate from the drawing code. Add a visible title, labels, and a nearby text or table summary so chart meaning is available without relying on marks alone.

## Solved review

1. **What is a D3 selection?** A wrapper around elements that supports selection and data-driven operations.
2. **What does `.data(values).join("rect")` do?** It connects values to matching rectangle elements, creating, updating, or removing them as needed.
3. **Why use a scale?** To map a data range to a visual range such as pixel positions or color values.

## Solved exercise

Create one circle per value and set its radius from that value:

~~~js
const values = [3, 6, 9];
d3.select("svg")
    .selectAll("circle")
    .data(values)
    .join("circle")
    .attr("cx", (_, index) => 20 + index * 30)
    .attr("cy", 30)
    .attr("r", (value) => value);
~~~

Three circles are drawn with radii 3, 6, and 9.

## Solved coding challenge

Create labeled horizontal bars whose widths reflect values:

~~~js
const data = [
    { label: "Read", value: 30 },
    { label: "Build", value: 55 },
];

const row = d3.select("svg").selectAll("g").data(data).join("g")
    .attr("transform", (_, index) => `translate(0, ${index * 36})`);

row.append("rect")
    .attr("x", 70)
    .attr("y", 4)
    .attr("width", (entry) => entry.value * 3)
    .attr("height", 22);

row.append("text")
    .attr("x", 8)
    .attr("y", 21)
    .text((entry) => entry.label);
~~~

Each data record creates one group with a label and a bar whose length reflects its value.

| [Previous: Display Data with Google Charts](259-display-data-with-google-charts.md) | [Next: Exchange Data with AJAX](261-exchange-data-with-ajax.md) |
| --- | ---: |
## References

- [D3 documentation](https://d3js.org/)
