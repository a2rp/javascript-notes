| [Previous: Coordinate Shared Data with Atomics](250-coordinate-shared-data-with-atomics.md) | [Next: Work with DOM Nodes](252-work-with-dom-nodes.md) |
| --- | ---: |

# 251 - Navigate the Document with the DOM

**Course section:** Document structure and collections  
**Prerequisites:** HTML elements, JavaScript objects, and browser events.  
**Core idea:** The DOM represents an HTML document as connected objects that scripts can find, inspect, and update.

## Find elements

~~~html
<main id="content">
    <h1 class="title">Learning notes</h1>
</main>
~~~

~~~js
const main = document.getElementById("content");
const heading = document.querySelector(".title");
console.log(main, heading.textContent);
~~~

Use `querySelector` to find the first matching CSS selector and `querySelectorAll` to find all matches. Prefer specific, meaningful selectors.

## Move between related nodes

~~~js
const heading = document.querySelector("h1");
console.log(heading.parentElement);
console.log(heading.nextElementSibling);
~~~

DOM relationships include parent, child, and sibling relationships. `parentElement`, `children`, `firstElementChild`, and `nextElementSibling` focus on elements. Properties such as `parentNode` and `childNodes` can also include text and comment nodes.

## Update content safely

~~~js
const message = document.querySelector("#message");
message.textContent = "Ready to learn";
~~~

Use `textContent` for plain text. Assigning untrusted text to `innerHTML` can interpret it as markup, so avoid that unless the HTML is trusted and intentionally sanitized.

## Solved review

1. **What does the DOM model?** A document as objects connected in a tree.
2. **Which method returns the first selector match?** `document.querySelector`.
3. **Which sibling property skips text nodes?** `nextElementSibling`.

## Solved exercise

Find a list and count its direct element children:

~~~js
const list = document.querySelector("ul");
console.log(list.children.length);
~~~

`children` counts element nodes only.

## Solved coding challenge

Find each card and update its heading text using safe text content:

~~~js
document.querySelectorAll(".card h2").forEach((heading, index) => {
    heading.textContent = `Lesson ${index + 1}`;
});
~~~

The loop selects each card heading and assigns a plain text label.

| [Previous: Coordinate Shared Data with Atomics](250-coordinate-shared-data-with-atomics.md) | [Next: Work with DOM Nodes](252-work-with-dom-nodes.md) |
| --- | ---: |
## References

- [DOM introduction](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction)
