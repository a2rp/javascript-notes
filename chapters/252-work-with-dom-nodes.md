| [Previous: Navigate the Document with the DOM](251-navigate-the-document-with-the-dom.md) | [Next: Read an HTMLCollection](253-read-an-htmlcollection.md) |
| --- | ---: |

# 252 - Work with DOM Nodes

**Course section:** Document structure and collections  
**Prerequisites:** Chapter 251 and basic HTML.  
**Core idea:** DOM nodes represent different parts of a document, including elements, text, comments, and the document itself.

## Element nodes and text nodes

~~~html
<p>Hello <strong>there</strong></p>
~~~

The `p` and `strong` are element nodes. The text between tags is represented by text nodes. Whitespace in HTML may also create text nodes, which is why `childNodes` can contain more entries than `children`.

~~~js
const paragraph = document.querySelector("p");
console.log(paragraph.childNodes.length);
console.log(paragraph.children.length);
~~~

## Create and attach nodes

~~~js
const item = document.createElement("li");
item.textContent = "Practice DOM nodes";
document.querySelector("ul").append(item);
~~~

`append` can add nodes or text. `appendChild` adds a node and returns it. `remove` detaches a node from its parent.

## Replace and clone nodes

~~~js
const original = document.querySelector(".notice");
const copy = original.cloneNode(true);
copy.classList.add("notice-copy");
original.after(copy);
~~~

Passing `true` to `cloneNode` copies descendants too. Cloning does not automatically copy event listeners registered with `addEventListener`.

## Solved review

1. **What can `childNodes` include besides elements?** Text and comment nodes.
2. **How do you create an element?** Call `document.createElement` with a tag name.
3. **What does `cloneNode(true)` copy?** The node and its descendants.

## Solved exercise

Create a paragraph and append it to the page:

~~~js
const note = document.createElement("p");
note.textContent = "Use textContent for plain text.";
document.body.append(note);
~~~

The new paragraph appears at the end of the body.

## Solved coding challenge

Build a list from an array without parsing strings as HTML:

~~~js
const topics = ["Elements", "Nodes", "Collections"];
const list = document.createElement("ul");

for (const topic of topics) {
    const item = document.createElement("li");
    item.textContent = topic;
    list.append(item);
}

document.body.append(list);
~~~

Every list item is created as a node and filled with plain text.

| [Previous: Navigate the Document with the DOM](251-navigate-the-document-with-the-dom.md) | [Next: Read an HTMLCollection](253-read-an-htmlcollection.md) |
| --- | ---: |
## References

- [Node](https://developer.mozilla.org/en-US/docs/Web/API/Node)
