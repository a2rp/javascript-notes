# Chapter 144 - Read the Browser Document Object

| Previous | Next |
| --- | --- |
| [Animate an Element with JavaScript](143-animate-an-element-with-javascript.md) | [Use Common DOM Element Properties and Methods](145-use-common-dom-element-properties-and-methods.md) |

The browser's `document` object represents the current HTML page. It provides access to the document's metadata, root elements, forms, images, links, and DOM selection methods.

## Read document information

~~~js
console.log(document.title);
console.log(document.URL);
console.log(document.characterSet);
~~~

`document.title` can also be updated. The title is shown in browser tabs and may be used by assistive technology and search results.

~~~js
document.title = "Coastal Field Notes";
~~~

## Access the document structure

~~~js
const html = document.documentElement;
const head = document.head;
const body = document.body;

console.log(html.lang);
console.log(head.querySelector("meta[name='description']"));
console.log(body.children.length);
~~~

Prefer normal DOM selectors when selecting specific page elements. Collections such as `document.forms`, `document.images`, and `document.links` can be convenient when working with those element types.

~~~js
console.log(`Forms on page: ${document.forms.length}`);
console.log(`Images on page: ${document.images.length}`);
~~~

## Wait for document parsing

For an external classic script with `defer`, the document is parsed before the script runs. Otherwise, listen for `DOMContentLoaded` if code must wait for the initial HTML to be parsed.

~~~js
document.addEventListener("DOMContentLoaded", () => {
    console.log("Initial HTML is ready.");
});
~~~

`document.readyState` can report `loading`, `interactive`, or `complete`. Avoid using `document.write()` to update a loaded page because it can replace the document.

## Exercises with answers

1. **Which property reads the current page title?**

   `document.title`.

2. **What does `document.documentElement` refer to?**

   The root `<html>` element.

3. **Which event can signal that the initial HTML has been parsed?**

   `DOMContentLoaded`.

### Coding challenge with solution

Set the document title from the main heading, and report how many forms are present.

~~~js
const mainHeading = document.querySelector("main h1");

if (mainHeading) {
    document.title = mainHeading.textContent.trim();
}

console.log(`Forms: ${document.forms.length}`);
~~~

| Previous | Next |
| --- | --- |
| [Animate an Element with JavaScript](143-animate-an-element-with-javascript.md) | [Use Common DOM Element Properties and Methods](145-use-common-dom-element-properties-and-methods.md) |
## References

- [Document interface](https://developer.mozilla.org/en-US/docs/Web/API/Document)
