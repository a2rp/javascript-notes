# Chapter 137 - Connect JavaScript to the Browser Document

| Previous | Next |
| --- | --- |
| [Trace JavaScript Project History](136-trace-javascript-project-history.md) | [Use the Browser DOM API](138-use-the-browser-dom-api.md) |

The Document Object Model, or DOM, is the browser's object representation of a page. JavaScript can use the DOM to find elements, read or change content, update attributes and styles, and respond to events.

## The page becomes a tree

The browser reads HTML and creates nodes connected in a tree. Elements, text, and attributes are represented as parts of that document model.

~~~html
<main>
    <h1>Trail Journal</h1>
    <p id="summary">A short note.</p>
</main>
~~~

The `main` element contains the heading and paragraph. The paragraph contains text, and its `id` is an attribute.

## Select an element and change its text

~~~js
const summary = document.getElementById("summary");
summary.textContent = "Three paths are open today.";
~~~

`document` is the entry point to the current page. `getElementById()` finds an element by its `id`. `textContent` reads or writes text inside an element.

## DOM methods and properties

A method is an operation you call, such as `getElementById()`. A property is data you read or set, such as `textContent` or `id`.

~~~js
const heading = document.querySelector("h1");
console.log(heading.textContent);
heading.textContent = "Trail Journal - Today";
~~~

`querySelector()` accepts a CSS selector and returns the first matching element or `null` when no match exists.

## Wait until elements exist

Place a classic script before the closing `</body>` tag, use `defer` on an external classic script, or wait for the document to be parsed. Otherwise, a selector can run before the target element exists.

~~~html
<script src="app.js" defer></script>
~~~

## Exercises with answers

1. **What does DOM stand for?**

   Document Object Model.

2. **What is the difference between `document.querySelector()` and `textContent`?**

   `querySelector()` is a method that finds an element. `textContent` is a property containing the element's text.

3. **What can happen if JavaScript selects an element before it exists?**

   The selector can return `null`, and using a property on that value can cause a TypeError.

### Coding challenge with solution

Update the page's heading and summary from JavaScript, checking that each element exists.

~~~js
const pageHeading = document.querySelector("h1");
const pageSummary = document.querySelector("#summary");

if (pageHeading) pageHeading.textContent = "Coastal Trail Journal";
if (pageSummary) pageSummary.textContent = "The western path is open.";
~~~

| Previous | Next |
| --- | --- |
| [Trace JavaScript Project History](136-trace-javascript-project-history.md) | [Use the Browser DOM API](138-use-the-browser-dom-api.md) |
## References

- [Document](https://developer.mozilla.org/en-US/docs/Web/API/Document)
