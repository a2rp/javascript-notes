| [Previous: Build an Interactive Plot with Plotly](257-build-an-interactive-plot-with-plotly.md) | [Next: Display Data with Google Charts](259-display-data-with-google-charts.md) |
| --- | ---: |

# 258 - Create a Chart with Chart.js

**Course section:** Browser graphics and data visualization  
**Prerequisites:** Chapter 256 and JavaScript arrays.  
**Core idea:** Chart.js creates responsive charts from a canvas, a chart type, labels, datasets, and options.

## Prepare a canvas

~~~html
<canvas id="weekly-chart" aria-label="Weekly tasks completed" role="img"></canvas>
<p id="weekly-summary">Tasks completed rose from 4 to 8 over three weeks.</p>
~~~

Provide an adjacent summary or data table because the canvas chart itself is not a semantic table.

## Create a bar chart

~~~js
const canvas = document.querySelector("#weekly-chart");

new Chart(canvas, {
    type: "bar",
    data: {
        labels: ["Week 1", "Week 2", "Week 3"],
        datasets: [{
            label: "Tasks completed",
            data: [4, 6, 8],
            backgroundColor: "#527da5",
        }],
    },
    options: {
        responsive: true,
        scales: { y: { beginAtZero: true } },
    },
});
~~~

Chart.js supports bar, line, pie, doughnut, radar, and other chart types. Its configuration separates data from display options.

## Update and clean up

Keep the chart instance if you need to update it later:

~~~js
chart.data.datasets[0].data = [5, 7, 9];
chart.update();
~~~

When replacing a chart on the same canvas, destroy the old chart instance first.

## Solved review

1. **What element does Chart.js draw into?** A canvas element.
2. **Where are category names stored?** In `data.labels`.
3. **How do you refresh changed chart data?** Call `chart.update()`.

## Solved exercise

Configure a line chart with two days of values:

~~~js
const data = {
    labels: ["Mon", "Tue"],
    datasets: [{ label: "Minutes", data: [25, 40] }],
};
~~~

The dataset associates each day with one number of minutes.

## Solved coding challenge

Create a chart instance and update its second value:

~~~js
const chart = new Chart(document.querySelector("canvas"), {
    type: "line",
    data: { labels: ["A", "B"], datasets: [{ label: "Score", data: [2, 3] }] },
});

chart.data.datasets[0].data[1] = 5;
chart.update();
~~~

The chart redraws with a score of five for category B.

| [Previous: Build an Interactive Plot with Plotly](257-build-an-interactive-plot-with-plotly.md) | [Next: Display Data with Google Charts](259-display-data-with-google-charts.md) |
| --- | ---: |
## References

- [Chart.js documentation](https://www.chartjs.org/docs/latest/)
