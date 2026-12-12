# Chapter 140 - Change Page Content Safely

| Previous | Next |
| --- | --- |
| [Select Browser DOM Elements](139-select-browser-dom-elements.md) | [Change Page Styles with JavaScript](141-change-page-styles-with-javascript.md) |

JavaScript can change text, attributes, and child elements in the DOM. Choose an API based on whether you intend to insert plain text or trusted markup.

## Use textContent for text

~~~js
const message = document.querySelector("#message");
message.textContent = "Your settings were saved.";
~~~

`textContent` treats the value as text. If the value contains `<strong>`, the browser displays those characters rather than interpreting them as an element.

~~~js
message.textContent = "<strong>Saved</strong>";
~~~

## Use innerHTML only for trusted markup

~~~js
const card = document.querySelector("#card");
card.innerHTML = "<strong>Featured</strong> <span>New item</span>";
~~~

`innerHTML` parses a string as HTML. Do not insert untrusted input into it, because attacker-controlled markup can create cross-site scripting risks. Use `textContent` or build elements with DOM methods instead.

~~~js
const list = document.querySelector("#results");
const item = document.createElement("li");
item.textContent = userProvidedName;
list.append(item);
~~~

## Change attributes and form values

~~~js
const image = document.querySelector("#cover");
image.setAttribute("alt", "A blue book on a desk");
image.src = "/images/blue-book.jpg";

const search = document.querySelector("#search");
search.value = "coast";
~~~

Property access is convenient for common attributes and form control values. `setAttribute()` works with attribute names directly.

## Avoid document.write for page updates

`document.write()` was used in simple early examples, but calling it after a page has loaded can replace the document. Use DOM methods to update a specific part of the page.

## Exercises with answers

1. **Which property should display user-provided text?**

   `textContent`.

2. **Why can inserting untrusted text into `innerHTML` be unsafe?**

   The browser parses it as markup, which can allow unwanted executable content.

3. **How can you safely make a new list item from user input?**

   Create an `li` with `document.createElement()`, set `textContent`, then append it.

### Coding challenge with solution

Create a list of search results from an array of user-provided labels without parsing the labels as HTML.

~~~js
function renderResults(labels, list) {
    const fragment = document.createDocumentFragment();

    for (const label of labels) {
        const item = document.createElement("li");
        item.textContent = label;
        fragment.append(item);
    }

    list.replaceChildren(fragment);
}

renderResults(["Harbor", "<script>not markup</script>"], document.querySelector("#results"));
~~~

| Previous | Next |
| --- | --- |
| [Select Browser DOM Elements](139-select-browser-dom-elements.md) | [Change Page Styles with JavaScript](141-change-page-styles-with-javascript.md) |
## References

- [Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
