| [Previous: Read and Update jQuery Elements](272-read-and-update-jquery-elements.md) | [Next: Change the DOM with jQuery](274-change-the-dom-with-jquery.md) |
| --- | ---: |

# 273 - Change Styles with jQuery

**Course section:** jQuery and legacy DOM patterns  
**Prerequisites:** Chapter 271 and basic CSS.  
**Core idea:** jQuery's `.css()` reads a computed style value or sets inline styles on every matched element.

## Read a computed style

~~~js
const color = $("#notice").css("color");
console.log(color);
~~~

The returned value reflects the browser's computed style for the first matched element.

## Set one or more style properties

~~~js
$(".card").css("border-color", "steelblue");

$(".card").css({
    padding: "1rem",
    opacity: 1,
});
~~~

Setting styles directly is useful for small dynamic values. For reusable visual states, define CSS classes and toggle them from JavaScript.

~~~js
$("#notice").addClass("notice--success");
~~~

This keeps presentation rules in CSS and behavior in JavaScript.

## Solved review

1. **What does `.css("color")` return?** The computed color of the first matched element.
2. **How can several styles be set at once?** Pass an object of property and value pairs.
3. **Why prefer classes for reusable styles?** They keep design rules centralized in CSS.

## Solved exercise

Set the width on all progress bars:

~~~js
$(".progress-bar").css("width", "60%");
~~~

Every matching bar receives the inline width.

## Solved coding challenge

Toggle a warning class when a field is empty:

~~~js
const $field = $("#email");
const isEmpty = $field.val().trim() === "";
$field.toggleClass("field--warning", isEmpty);
~~~

The class is present only while the field is empty. CSS controls how that state looks.

| [Previous: Read and Update jQuery Elements](272-read-and-update-jquery-elements.md) | [Next: Change the DOM with jQuery](274-change-the-dom-with-jquery.md) |
| --- | ---: |
## References

- [jQuery CSS methods](https://api.jquery.com/category/css/)
