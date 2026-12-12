# Chapter 145 - Use Common DOM Element Properties and Methods

| Previous | Next |
| --- | --- |
| [Read the Browser Document Object](144-read-the-browser-document-object.md) | [Understand Browser Events](146-understand-browser-events.md) |

DOM elements have properties for their content and attributes, methods for finding and changing nodes, and event methods for responding to people.

## Content and attributes

- `textContent` reads or replaces text inside an element.
- `innerHTML` reads or replaces parsed HTML. Avoid inserting untrusted text.
- `id`, `title`, and `className` read or update common element attributes.
- `getAttribute()`, `setAttribute()`, `hasAttribute()`, and `removeAttribute()` work with attribute names.
- `classList.add()`, `remove()`, `toggle()`, and `contains()` manage classes.

~~~js
const notice = document.querySelector("#notice");
notice.textContent = "Saved";
notice.classList.add("is-visible");
notice.setAttribute("role", "status");
~~~

## Relationships and selectors

- `children` returns child elements.
- `parentElement` returns an element's parent.
- `firstElementChild` and `lastElementChild` find the first or last child element.
- `nextElementSibling` and `previousElementSibling` find neighboring elements.
- `closest(selector)` searches upward for a matching ancestor.
- `matches(selector)` checks whether an element matches a selector.
- `querySelector()` and `querySelectorAll()` search within that element.

~~~js
const button = document.querySelector("button");
const card = button.closest(".card");

if (card?.matches(".card[data-active='true']")) {
    console.log(card.querySelector("h2")?.textContent);
}
~~~

## Create, move, and remove elements

- `document.createElement()` creates a new element.
- `append()` and `prepend()` add nodes at the end or beginning.
- `before()` and `after()` insert adjacent content.
- `remove()` removes an element from the document.
- `replaceChildren()` replaces all current children.

~~~js
const message = document.createElement("p");
message.textContent = "A new message";
document.querySelector("main").append(message);
~~~

## Focus, dimensions, and scrolling

`focus()` moves keyboard focus to a focusable element. `getBoundingClientRect()` reports an element's size and position relative to the viewport. `scrollIntoView()` scrolls an element into view. These methods should support a clear user task and preserve accessible focus behavior.

## Deprecated and risky APIs

Avoid deprecated document and element APIs such as `document.write()` for normal updates. Avoid methods that parse untrusted strings as HTML, such as `insertAdjacentHTML()`, unless the HTML is trusted or safely sanitized.

## Exercises with answers

1. **Which method finds the closest ancestor matching `.card`?**

   `element.closest(".card")`.

2. **Which property helps test whether an element already has a class?**

   `element.classList.contains("class-name")`.

3. **What method removes an element itself from the DOM?**

   `element.remove()`.

### Coding challenge with solution

Handle a click from a nested button and update the containing card's status using DOM methods.

~~~js
document.querySelector("#cards").addEventListener("click", (event) => {
    const button = event.target.closest("button[data-action='save']");
    if (!button) return;

    const card = button.closest(".card");
    const status = card?.querySelector(".status");
    if (!status) return;

    status.textContent = "Saved";
    status.classList.add("is-saved");
});
~~~

| Previous | Next |
| --- | --- |
| [Read the Browser Document Object](144-read-the-browser-document-object.md) | [Understand Browser Events](146-understand-browser-events.md) |
## References

- [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)
