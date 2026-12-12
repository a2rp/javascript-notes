| [Previous: Select Elements with jQuery](271-select-elements-with-jquery.md) | [Next: Change Styles with jQuery](273-change-styles-with-jquery.md) |
| --- | ---: |

# 272 - Read and Update jQuery Elements

**Course section:** jQuery and legacy DOM patterns  
**Prerequisites:** Chapter 271 and basic HTML forms.  
**Core idea:** jQuery methods read or update text, markup, form values, attributes, and properties on selected elements.

## Text and HTML are different

~~~js
$("#message").text("Welcome, learner");
$("#message").html("Welcome, <strong>learner</strong>");
~~~

`.text()` treats content as plain text. `.html()` parses markup. Never pass untrusted input to `.html()` because markup can execute scripts or event handlers.

## Read and set form values

~~~js
const email = $("#email").val();
$("#email").val("learner@example.test");
~~~

`.val()` is used for form control values. For checkbox and multi-select controls, account for their specific value behavior.

## Attributes and properties

~~~js
$("#profile-link").attr("href", "/profile");
$("#save-button").prop("disabled", true);
~~~

Use `.attr()` for HTML attributes and `.prop()` for current DOM properties such as `checked` or `disabled`.

## Solved review

1. **Which method safely inserts plain text?** `.text()`.
2. **Which method reads an input's current value?** `.val()`.
3. **Which method is suited to a live disabled state?** `.prop("disabled", value)`.

## Solved exercise

Read a search input and display the value as text:

~~~js
const query = $("#search").val();
$("#search-summary").text(`Searching for: ${query}`);
~~~

The search value is shown as plain text.

## Solved coding challenge

Handle a form submission and show its name field without a page reload:

~~~js
$("#profile-form").on("submit", function (event) {
    event.preventDefault();
    const name = $(this).find("[name='name']").val();
    $("#result").text(`Hello, ${name}`);
});
~~~

The handler prevents navigation, reads the form field, and safely updates the result.

| [Previous: Select Elements with jQuery](271-select-elements-with-jquery.md) | [Next: Change Styles with jQuery](273-change-styles-with-jquery.md) |
| --- | ---: |
## References

- [jQuery manipulation](https://api.jquery.com/category/manipulation/)
