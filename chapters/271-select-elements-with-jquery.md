| [Previous: Build Small AJAX Examples](270-build-small-ajax-examples.md) | [Next: Read and Update jQuery Elements](272-read-and-update-jquery-elements.md) |
| --- | ---: |

# 271 - Select Elements with jQuery

**Course section:** jQuery and legacy DOM patterns  
**Prerequisites:** CSS selectors and DOM selection.  
**Core idea:** jQuery's `$()` function turns a selector into a collection of matching elements with chainable methods.

## Load jQuery before using it

~~~html
<script src="./vendor/jquery.min.js"></script>
<script src="./app.js"></script>
~~~

The local jQuery script must load before code that calls `$`. The same selections can now be made with native methods such as `querySelector` and `querySelectorAll`.

## Select by tag, class, and ID

~~~js
const $allItems = $("li");
const $featured = $(".featured");
const $profile = $("#profile");
~~~

Most familiar CSS selectors work: descendant selectors, attribute selectors, and grouping selectors can select multiple matches.

~~~js
$(".notice, .warning").addClass("visible");
$("input[name='email']").attr("autocomplete", "email");
~~~

Prefer simple selectors that explain which elements are targeted.

## Run after the DOM is ready

~~~js
$(function () {
    $("#status").text("Page is ready");
});
~~~

This callback runs after the DOM has been parsed. Modern scripts can also use `defer` or modules to manage execution timing.

## Solved review

1. **What does `$()` return for a selector?** A jQuery collection of matching elements.
2. **Can one selector match multiple elements?** Yes, selectors such as `li` or `.notice` can match many.
3. **What must be true before calling jQuery code?** The jQuery library must already be loaded.

## Solved exercise

Select every checked checkbox:

~~~js
const $checked = $("input[type='checkbox']:checked");
console.log($checked.length);
~~~

The `length` property reports how many matches were found.

## Solved coding challenge

Highlight every list item with the `current` class:

~~~js
$("li.current").addClass("highlight");
~~~

The selector finds current list items and the method adds the class to each match.

| [Previous: Build Small AJAX Examples](270-build-small-ajax-examples.md) | [Next: Read and Update jQuery Elements](272-read-and-update-jquery-elements.md) |
| --- | ---: |
## References

- [jQuery selectors](https://api.jquery.com/category/selectors/)
