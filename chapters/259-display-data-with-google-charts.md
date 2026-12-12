| [Previous: Create a Chart with Chart.js](258-create-a-chart-with-chartjs.md) | [Next: Build Data Visualizations with D3](260-build-data-visualizations-with-d3.md) |
| --- | ---: |

# 259 - Display Data with Google Charts

**Course section:** Browser graphics and data visualization  
**Prerequisites:** Chapter 256 and JavaScript arrays.  
**Core idea:** Google Charts loads chart packages, converts rows into a data table, and draws a selected chart into a page element.

## Load the chart package

~~~html
<div id="chart" role="img" aria-label="Quarterly orders"></div>
<script src="https://www.gstatic.com/charts/loader.js"></script>
~~~

~~~js
google.charts.load("current", { packages: ["corechart"] });
google.charts.setOnLoadCallback(drawChart);
~~~

The callback runs after the chart library is ready.

## Build and draw a data table

~~~js
function drawChart() {
    const data = google.visualization.arrayToDataTable([
        ["Quarter", "Orders"],
        ["Q1", 120],
        ["Q2", 165],
        ["Q3", 148],
    ]);

    const options = {
        title: "Quarterly orders",
        legend: { position: "none" },
    };

    const chart = new google.visualization.ColumnChart(
        document.querySelector("#chart")
    );
    chart.draw(data, options);
}
~~~

The first row supplies column labels. Choose a chart class that matches the data and question.

## Redraw responsively

Charts may need to be redrawn after their container changes size. Observe the container with `ResizeObserver`, debounce if necessary, and call the chart's draw method with the same data and options.

## Solved review

1. **Why use `setOnLoadCallback`?** To wait until the requested Google Charts package has loaded.
2. **What does the first data row usually contain?** Column headings and data types.
3. **What should accompany visual output?** A clear title, labels, and a useful text or table alternative.

## Solved exercise

Create a two-column data table for product names and quantities:

~~~js
const data = google.visualization.arrayToDataTable([
    ["Product", "Quantity"],
    ["Pens", 18],
    ["Books", 7],
]);
~~~

The data table contains one string column and one numeric column.

## Solved coding challenge

Load and draw a pie chart for three categories:

~~~js
google.charts.load("current", { packages: ["corechart"] });
google.charts.setOnLoadCallback(() => {
    const data = google.visualization.arrayToDataTable([
        ["Category", "Share"],
        ["Learning", 45],
        ["Building", 35],
        ["Review", 20],
    ]);
    const chart = new google.visualization.PieChart(document.querySelector("#chart"));
    chart.draw(data, { title: "Time allocation" });
});
~~~

The chart is created after loading and draws the three labeled shares.

| [Previous: Create a Chart with Chart.js](258-create-a-chart-with-chartjs.md) | [Next: Build Data Visualizations with D3](260-build-data-visualizations-with-d3.md) |
| --- | ---: |
## References

- [Google Charts documentation](https://developers.google.com/chart)
