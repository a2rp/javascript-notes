| [Previous: Read an HTMLCollection](253-read-an-htmlcollection.md) | [Next: Draw Data with Browser Graphics](255-draw-data-with-browser-graphics.md) |
| --- | ---: |

# 254 - Read a NodeList

**Course section:** Document structure and collections  
**Prerequisites:** Chapters 251 to 253.  
**Core idea:** A `NodeList` is an indexed collection of nodes. Its behavior depends on the API that created it: some are live and others are static snapshots.

## Query selector results are static

~~~js
const buttons = document.querySelectorAll("button.action");
console.log(buttons.length);
~~~

`querySelectorAll` returns a static `NodeList`. Later matching elements are not added to that existing result.

## Iterate a NodeList

~~~js
document.querySelectorAll(".action").forEach((button) => {
    button.addEventListener("click", () => {
        console.log(button.textContent);
    });
});
~~~

NodeLists have `forEach`, `length`, and indexed access. Convert to an array with `Array.from` when you need array methods such as `map` or `filter`.

## Live and static examples

~~~js
const snapshot = document.querySelectorAll("li");
const liveNodes = document.getElementsByTagName("li");

const item = document.createElement("li");
document.querySelector("ul").append(item);

console.log(snapshot.length, liveNodes.length);
~~~

The snapshot stays at its original length; the live collection reflects the new list item. `childNodes` is another API that can return a live NodeList.

## Solved review

1. **Is the result of `querySelectorAll` live?** No, it is a static snapshot.
2. **Can a NodeList contain text nodes?** Yes, depending on the API that returned it.
3. **How do you use `map` on a NodeList?** Convert it with `Array.from` first.

## Solved exercise

Collect the text of every matching label:

~~~js
const labels = Array.from(document.querySelectorAll("label"));
const names = labels.map((label) => label.textContent.trim());
console.log(names);
~~~

The result is a normal array of strings.

## Solved coding challenge

Disable all buttons currently inside a form:

~~~js
const buttons = document.querySelectorAll("form button");
buttons.forEach((button) => {
    button.disabled = true;
});
~~~

Each button in the static snapshot is disabled.

| [Previous: Read an HTMLCollection](253-read-an-htmlcollection.md) | [Next: Draw Data with Browser Graphics](255-draw-data-with-browser-graphics.md) |
| --- | ---: |
## References

- [NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList)
