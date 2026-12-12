# Chapter 141 - Change Page Styles with JavaScript

| Previous | Next |
| --- | --- |
| [Change Page Content Safely](140-change-page-content-safely.md) | [Validate Form Values with JavaScript](142-validate-form-values-with-javascript.md) |

JavaScript can change an element's inline styles, but classes are usually easier to maintain when a visual state has several CSS rules.

## Change an inline style

~~~js
const notice = document.querySelector("#notice");
notice.style.color = "darkgreen";
notice.style.backgroundColor = "#e8f5e9";
~~~

Style property names use camelCase in JavaScript. For example, CSS `background-color` becomes `backgroundColor`.

## Toggle a CSS class

~~~css
.is-highlighted {
    background-color: #fff1b8;
    border-inline-start: 0.3rem solid #a66a00;
    padding: 0.75rem;
}
~~~

~~~js
const card = document.querySelector(".card");
card.classList.add("is-highlighted");
card.classList.toggle("is-highlighted");
~~~

`classList` can add, remove, toggle, or test classes. It keeps presentation rules in CSS and state changes in JavaScript.

## Read computed styles

`element.style` shows inline declarations, not every style applied from stylesheets. Use `getComputedStyle()` to inspect the final computed value.

~~~js
const color = getComputedStyle(card).backgroundColor;
console.log(color);
~~~

Use computed styles mainly for inspection. Avoid reading and writing layout properties repeatedly inside performance-sensitive loops.

## Respond to a user action

~~~js
const toggleButton = document.querySelector("#highlight-toggle");
const panel = document.querySelector("#panel");

toggleButton.addEventListener("click", () => {
    panel.classList.toggle("is-highlighted");
});
~~~

## Exercises with answers

1. **What is the JavaScript property name for CSS `font-size`?**

   `fontSize`.

2. **Why are classes often better than assigning many inline styles?**

   Classes keep design rules together in CSS and make states easier to reuse.

3. **How can you inspect the final color applied by stylesheets and inline styles?**

   Use `getComputedStyle(element).color`.

### Coding challenge with solution

Add a button that toggles a dark theme class on a page panel.

~~~html
<button id="theme-toggle" type="button">Toggle theme</button>
<section id="panel">Theme preview</section>
~~~

~~~css
.dark-theme { background: #171717; color: #f5f5f5; }
~~~

~~~js
const themeButton = document.querySelector("#theme-toggle");
const themePanel = document.querySelector("#panel");

themeButton.addEventListener("click", () => {
    themePanel.classList.toggle("dark-theme");
});
~~~

| Previous | Next |
| --- | --- |
| [Change Page Content Safely](140-change-page-content-safely.md) | [Validate Form Values with JavaScript](142-validate-form-values-with-javascript.md) |
## References

- [HTMLElement.style](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/style)
