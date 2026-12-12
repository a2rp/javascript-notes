# Chapter 139 - Select Browser DOM Elements

| Previous | Next |
| --- | --- |
| [Use the Browser DOM API](138-use-the-browser-dom-api.md) | [Change Page Content Safely](140-change-page-content-safely.md) |

Before changing a page, JavaScript needs to select the relevant element. Use an `id`, a CSS selector, or a collection method depending on what you need to find.

## Select one element

~~~html
<h1 id="page-title">Field Guide</h1>
<p class="intro">A short introduction.</p>
~~~

~~~js
const titleById = document.getElementById("page-title");
const firstIntro = document.querySelector(".intro");
const firstHeading = document.querySelector("h1");
~~~

`getElementById()` takes the id without a `#`. `querySelector()` takes a CSS selector and returns the first matching element, or `null` if none exists.

## Select multiple elements

~~~js
const allIntros = document.querySelectorAll(".intro");

allIntros.forEach((paragraph, index) => {
    console.log(index, paragraph.textContent);
});
~~~

`querySelectorAll()` returns a static `NodeList`. It is iterable and supports `forEach()`. `getElementsByClassName()` and `getElementsByTagName()` return live collections that reflect later document changes.

## Check selection results

~~~js
const notice = document.querySelector("#notice");

if (notice) {
    notice.textContent = "The page is ready.";
}
~~~

Selectors are evaluated when the code runs. If the script runs before the markup exists, the result can be `null`. A malformed selector passed to `querySelector()` can throw a `SyntaxError`.

## Scope a search to a parent

~~~js
const card = document.querySelector(".card");
const heading = card?.querySelector("h2");
~~~

Searching within a known parent avoids selecting an unrelated matching element elsewhere on the page.

## Exercises with answers

1. **What selector finds an element with `id="menu"` using `querySelector()`?**

   `"#menu"`.

2. **What does `getElementById()` return if no matching id exists?**

   `null`.

3. **What is one difference between `querySelectorAll()` and `getElementsByClassName()`?**

   `querySelectorAll()` returns a static NodeList. `getElementsByClassName()` returns a live collection.

### Coding challenge with solution

Select every checkbox in a settings panel and count how many are selected.

~~~js
const panel = document.querySelector("#settings");
const checkedCount = panel
    ? panel.querySelectorAll('input[type="checkbox"]:checked').length
    : 0;

console.log(`Selected settings: ${checkedCount}`);
~~~

| Previous | Next |
| --- | --- |
| [Use the Browser DOM API](138-use-the-browser-dom-api.md) | [Change Page Content Safely](140-change-page-content-safely.md) |
## References

- [Document.querySelector()](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector)
