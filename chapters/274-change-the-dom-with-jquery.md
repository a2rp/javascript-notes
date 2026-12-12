| [Previous: Change Styles with jQuery](273-change-styles-with-jquery.md) | [Next: Understand JSONP](275-understand-jsonp.md) |
| --- | ---: |

# 274 - Change the DOM with jQuery

**Course section:** jQuery and legacy DOM patterns  
**Prerequisites:** Chapters 271 to 273 and basic DOM structure.  
**Core idea:** jQuery provides methods to insert, replace, empty, and remove DOM content from selected elements.

## Insert elements

~~~js
$("#tasks").append("<li>Review the chapter</li>");
$("#tasks").prepend("<li>Start here</li>");
~~~

`.append()` inserts inside the end of each selected element. `.prepend()` inserts inside the beginning. `.before()` and `.after()` insert siblings.

## Update and remove content

~~~js
$("#tasks").empty();
$(".temporary-message").remove();
~~~

`.empty()` removes children while keeping the selected container. `.remove()` removes the selected elements themselves and their associated jQuery data and event handlers.

## Treat HTML strings carefully

~~~js
$("#result").text(userProvidedTitle);
~~~

Use `.text()` for plain text. Methods that accept HTML strings, including `.append()` and `.html()`, can interpret markup. Never pass untrusted strings into those methods.

## Solved review

1. **Which method inserts at the end of an element's children?** `.append()`.
2. **How does `.empty()` differ from `.remove()`?** `.empty()` keeps the container and removes its children; `.remove()` removes the selected element.
3. **What is safer for user-provided text?** `.text()`.

## Solved exercise

Add an item using text rather than an HTML string:

~~~js
const $item = $("<li>").text("Practice selectors");
$("#topics").append($item);
~~~

The text is assigned as content and the list item is appended.

## Solved coding challenge

Add a remove button to each task using delegated events:

~~~js
$("#tasks").on("click", ".remove-task", function () {
    $(this).closest("li").remove();
});
~~~

Delegation on the list also handles remove buttons added later.

| [Previous: Change Styles with jQuery](273-change-styles-with-jquery.md) | [Next: Understand JSONP](275-understand-jsonp.md) |
| --- | ---: |
## References

- [jQuery DOM insertion](https://api.jquery.com/category/manipulation/dom-insertion-inside/)
