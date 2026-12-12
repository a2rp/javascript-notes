| [Previous: Read a NodeList](254-read-a-nodelist.md) | [Next: Draw with the Canvas API](256-draw-with-the-canvas-api.md) |
| --- | ---: |

# 255 - Draw Data with Browser Graphics

**Course section:** Browser graphics and data visualization  
**Prerequisites:** HTML, CSS, JavaScript arrays, and DOM selection.  
**Core idea:** Browser graphics tools turn data into visual marks, from hand-drawn pixels to charts built by visualization libraries.

## Pick a tool for the task

- Use **Canvas** for custom pixel-based drawing, animation, or many repeated marks.
- Use **SVG** when scalable individual shapes should remain part of the document.
- Use a charting library when data charts need axes, tooltips, legends, or interactions.
- Use CSS and HTML for ordinary interface elements and simple diagrams.

## Think about data and labels

A useful chart needs more than colored shapes. Decide what question it answers, choose an appropriate visual form, label units, and provide a readable text alternative or summary.

~~~js
const monthlyVisitors = [
    { month: "Jan", visitors: 120 },
    { month: "Feb", visitors: 185 },
    { month: "Mar", visitors: 160 },
];

console.log(monthlyVisitors.map((entry) => entry.visitors));
~~~

Keep source data separate from presentation so the same values can drive a chart, summary, and accessible table.

## Solved review

1. **When might Canvas be a good fit?** For custom pixel-oriented drawing or many rapidly updated marks.
2. **When is SVG useful?** When scalable individual shapes and their document relationships are valuable.
3. **What should accompany a chart?** Clear labels, units, and a useful accessible summary or data alternative.

## Solved exercise

Choose a display method for a small static list of five product prices:

~~~html
<table>
    <caption>Product prices in dollars</caption>
    <thead><tr><th scope="col">Product</th><th scope="col">Price</th></tr></thead>
    <tbody>
        <tr><th scope="row">Notebook</th><td>$4.50</td></tr>
    </tbody>
</table>
~~~

A semantic table is a strong choice because the data is small, static, and tabular.

## Solved coding challenge

Prepare values and a text summary before plotting them:

~~~js
const scores = [12, 18, 15];
const total = scores.reduce((sum, score) => sum + score, 0);
const summary = `Three scores total ${total}; the average is ${total / scores.length}.`;
console.log(summary);
~~~

The summary can be displayed beside a visual chart for users who do not rely on the graphic alone.

| [Previous: Read a NodeList](254-read-a-nodelist.md) | [Next: Draw with the Canvas API](256-draw-with-the-canvas-api.md) |
| --- | ---: |
## References

- [Canvas tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial)
