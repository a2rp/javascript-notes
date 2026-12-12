# Chapter 138 - Use the Browser DOM API

| Previous | Next |
| --- | --- |
| [Connect JavaScript to the Browser Document](137-connect-javascript-to-the-browser-document.md) | [Select Browser DOM Elements](139-select-browser-dom-elements.md) |

The DOM API is the set of browser-provided methods and properties JavaScript uses to work with a page. It can select elements, inspect their values, change the document, update attributes, and register event listeners.

## Find and inspect elements

~~~js
const title = document.getElementById("page-title");
const firstCard = document.querySelector(".card");
const allCards = document.querySelectorAll(".card");

console.log(title?.textContent);
console.log(allCards.length);
~~~

Modern projects often use `querySelector()` and `querySelectorAll()` because they accept CSS selectors.

## Change content and attributes

~~~js
const link = document.querySelector("a");
link.textContent = "Read the guide";
link.setAttribute("href", "/guide.html");
~~~

Use `textContent` for plain text. Use `innerHTML` only when intentionally working with trusted HTML. Do not put untrusted user input into `innerHTML`.

## Create and add nodes

~~~js
const item = document.createElement("li");
item.textContent = "Pack water";
document.querySelector("ul").append(item);
~~~

Other useful methods include `append()`, `prepend()`, `replaceChildren()`, and `remove()`. Use methods that clearly express how the document should change.

## Register behavior

~~~js
const button = document.querySelector("button");
button.addEventListener("click", () => {
    console.log("Button activated");
});
~~~

`addEventListener()` connects browser events to a callback. Later chapters cover event types and event objects in more detail.

## Methods and properties belong to objects

`document.createElement()` is a method on `document`. `item.textContent` is a property on an element. Browser developer tools can inspect available methods and properties while you experiment.

## Exercises with answers

1. **Which DOM method creates a new paragraph element?**

   `document.createElement("p")`.

2. **Which property is suitable for inserting plain user-provided text?**

   `textContent`.

3. **How do you remove an existing element from the page?**

   Call its `remove()` method.

### Coding challenge with solution

Create a button that appends a new list item each time it is activated.

~~~js
const addButton = document.querySelector("#add");
const list = document.querySelector("#items");
let itemNumber = 1;

addButton.addEventListener("click", () => {
    const item = document.createElement("li");
    item.textContent = `Item ${itemNumber}`;
    itemNumber += 1;
    list.append(item);
});
~~~

| Previous | Next |
| --- | --- |
| [Connect JavaScript to the Browser Document](137-connect-javascript-to-the-browser-document.md) | [Select Browser DOM Elements](139-select-browser-dom-elements.md) |
## References

- [DOM API](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
