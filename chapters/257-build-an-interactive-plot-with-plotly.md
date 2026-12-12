| [Previous: Draw with the Canvas API](256-draw-with-the-canvas-api.md) | [Next: Create a Chart with Chart.js](258-create-a-chart-with-chartjs.md) |
| --- | ---: |

# 257 - Build an Interactive Plot with Plotly

**Course section:** Browser graphics and data visualization  
**Prerequisites:** Chapter 256 and JavaScript arrays.  
**Core idea:** Plotly turns trace data and layout settings into interactive browser charts.

## Load the library

For a simple browser page, load Plotly from a trusted script source or install it through the project's package manager. Pin and review the version used by a real project.

~~~html
<div id="visitors-chart" aria-label="Monthly visitors chart"></div>
<script src="https://cdn.plot.ly/plotly-2.35.2.min.js"></script>
~~~

## Create a plot

~~~js
const trace = {
    x: ["Jan", "Feb", "Mar"],
    y: [120, 185, 160],
    type: "bar",
    name: "Visitors",
};

const layout = {
    title: "Monthly visitors",
    xaxis: { title: "Month" },
    yaxis: { title: "People" },
};

Plotly.newPlot("visitors-chart", [trace], layout, { responsive: true });
~~~

Each trace describes a data series. Layout describes axes and presentation. `newPlot` returns a Promise, so it can be awaited when later code depends on the rendered chart.

## Update plotted data

~~~js
Plotly.restyle("visitors-chart", { y: [[130, 190, 170]] });
~~~

Use a text summary or table alongside the visual, and label chart axes clearly.

## Solved review

1. **What does a Plotly trace describe?** One data series and its chart type.
2. **What does layout configure?** Titles, axes, and other chart presentation settings.
3. **What should a chart provide besides marks?** Meaningful labels and an accessible text or tabular alternative.

## Solved exercise

Create a line trace for three temperatures:

~~~js
const temperatureTrace = {
    x: ["Morning", "Noon", "Evening"],
    y: [16, 24, 19],
    type: "scatter",
    mode: "lines+markers",
};
~~~

The trace maps each time label to a temperature and displays a line with points.

## Solved coding challenge

Plot two series with descriptive names:

~~~js
const traces = [
    { x: ["A", "B", "C"], y: [4, 7, 5], type: "bar", name: "Current" },
    { x: ["A", "B", "C"], y: [3, 5, 6], type: "bar", name: "Previous" },
];

Plotly.newPlot("comparison", traces, { barmode: "group", title: "Period comparison" });
~~~

The grouped bars compare two named data series for each category.

| [Previous: Draw with the Canvas API](256-draw-with-the-canvas-api.md) | [Next: Create a Chart with Chart.js](258-create-a-chart-with-chartjs.md) |
| --- | ---: |
## References

- [Plotly JavaScript documentation](https://plotly.com/javascript/)
