| [Previous: Work with DOM Nodes](252-work-with-dom-nodes.md) | [Next: Read a NodeList](254-read-a-nodelist.md) |
| --- | ---: |

# 253 - Read an HTMLCollection

**Course section:** Document structure and collections  
**Prerequisites:** Chapters 251 and 252.  
**Core idea:** An `HTMLCollection` is an indexed, array-like collection of element nodes, and many DOM APIs return it as a live view.

## Get a collection

~~~html
<section class="panel">First</section>
<section class="panel">Second</section>
~~~

~~~js
const panels = document.getElementsByClassName("panel");
console.log(panels.length);
console.log(panels[0].textContent);
~~~

`getElementsByTagName` and `children` can also return an `HTMLCollection`. Use an index or `item(index)` to access an element.

## A live collection changes with the DOM

~~~js
const items = document.getElementsByClassName("item");
console.log(items.length);

const newItem = document.createElement("div");
newItem.className = "item";
document.body.append(newItem);
console.log(items.length);
~~~

The second length reflects the new matching element because this collection is live. Removing matching elements while iterating forward can skip entries as indexes shift.

## Convert when array methods help

~~~js
const itemArray = Array.from(items);
itemArray.forEach((item) => item.classList.add("checked"));
~~~

Converting takes a snapshot of the current elements. The resulting array does not update when the document changes.

## Solved review

1. **Does an HTMLCollection contain text nodes?** No, it contains elements.
2. **What does live mean?** The collection reflects matching DOM changes automatically.
3. **How do you make an array snapshot?** Use `Array.from(collection)`.

## Solved exercise

Read the first heading from a live tag collection:

~~~js
const headings = document.getElementsByTagName("h2");
console.log(headings.item(0)?.textContent ?? "No heading");
~~~

`item(0)` returns the first match or `null`.

## Solved coding challenge

Safely add a class to all current matching rows using an array snapshot:

~~~js
const rows = Array.from(document.getElementsByClassName("row"));
rows.forEach((row) => row.classList.add("reviewed"));
~~~

The snapshot keeps iteration stable even if the live collection would change during updates.

| [Previous: Work with DOM Nodes](252-work-with-dom-nodes.md) | [Next: Read a NodeList](254-read-a-nodelist.md) |
| --- | ---: |
## References

- [HTMLCollection](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCollection)
