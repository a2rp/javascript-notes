| [Previous: Give Web Pages Behavior with JavaScript](001-give-web-pages-behavior-with-javascript.md) | [Next: Connect JavaScript Files to HTML Pages](003-connect-javascript-files-to-html-pages.md) |
| --- | ---: |

# 002 - Make Web Pages Respond with JavaScript

**Course section:** JavaScript foundations  
**Prerequisites:** Chapter 001 - Give Web Pages Behavior with JavaScript. Basic HTML is helpful.  
**Core idea:** JavaScript can read and update page content, attributes, and styles, as well as calculate and validate information.

## A page can respond to a person

HTML gives a page its structure. CSS controls its appearance. JavaScript can make the page react when something happens, such as a button click or form submission.

For example, a reading page can reveal an explanation when a reader selects a button. A shopping page can calculate a total. A form can check that the required information is present before it is submitted.

JavaScript running in a browser can work with the page through the Document Object Model, usually shortened to DOM. The DOM represents the document as objects that JavaScript can find and update.

## Display a message on the page

This example selects a paragraph by its id, then changes its plain text when a button is clicked.

~~~html
<p id="status">No update yet.</p>
<button id="update-button" type="button">Show an update</button>

<script>
    const status = document.querySelector("#status");
    const updateButton = document.querySelector("#update-button");

    updateButton.addEventListener("click", () => {
        status.textContent = "The page responded to your click.";
    });
</script>
~~~

The selector starts with `#` because it is looking for an id. `textContent` changes the text inside the paragraph. The event listener waits for a click before running the function.

For plain text, `textContent` is a clear default. `innerHTML` asks the browser to interpret a string as markup, so do not use it for text that came from a person or another untrusted source.

## Update an attribute

HTML elements can have attributes such as `src`, `alt`, `href`, and `disabled`. JavaScript can change an attribute when the page needs to respond.

~~~html
<button id="toggle-light" type="button" aria-pressed="false">
    Turn the light on
</button>
<p id="light-status">The light is off.</p>

<script>
    const toggleButton = document.querySelector("#toggle-light");
    const lightStatus = document.querySelector("#light-status");

    toggleButton.addEventListener("click", () => {
        const isOn = toggleButton.getAttribute("aria-pressed") === "true";

        toggleButton.setAttribute("aria-pressed", String(!isOn));
        toggleButton.textContent = isOn ? "Turn the light on" : "Turn the light off";
        lightStatus.textContent = isOn ? "The light is off." : "The light is on.";
    });
</script>
~~~

The example uses text to represent a simple on or off state. `getAttribute` reads an attribute, and `setAttribute` updates one. The `aria-pressed` attribute communicates the button state to assistive technology.

Some common attributes have convenient properties too. For instance, `image.src` can read or set an image source, and `link.href` can read or set a link destination. When setting a link from user input, validate the destination before using it.

## Change an element's appearance

JavaScript can change a style property directly. The property names use JavaScript casing, so CSS `font-size` becomes `fontSize`.

~~~html
<p id="highlight">This message can be highlighted.</p>
<button id="highlight-button" type="button">Highlight message</button>

<script>
    const highlight = document.querySelector("#highlight");
    const highlightButton = document.querySelector("#highlight-button");

    highlightButton.addEventListener("click", () => {
        highlight.style.fontSize = "1.25rem";
        highlight.style.color = "darkslateblue";
    });
</script>
~~~

For a larger set of appearance changes, define a CSS class and use `classList` from JavaScript. This keeps design rules in CSS and behavior in JavaScript.

~~~html
<style>
    .is-highlighted {
        color: darkslateblue;
        font-size: 1.25rem;
        font-weight: 700;
    }
</style>

<p id="notice">A class can control several style rules.</p>
<button id="class-button" type="button">Toggle highlight</button>

<script>
    const notice = document.querySelector("#notice");
    const classButton = document.querySelector("#class-button");

    classButton.addEventListener("click", () => {
        notice.classList.toggle("is-highlighted");
    });
</script>
~~~

`classList.toggle` adds the class if it is missing and removes it if it is already present.

## Hide and show content

An element's `hidden` property can control whether it is displayed. This can be useful for a small disclosure, such as an answer or hint.

~~~html
<button id="hint-button" type="button" aria-expanded="false">
    Show hint
</button>
<p id="hint" hidden>Try selecting the paragraph by its id.</p>

<script>
    const hintButton = document.querySelector("#hint-button");
    const hint = document.querySelector("#hint");

    hintButton.addEventListener("click", () => {
        const willShowHint = hint.hidden;

        hint.hidden = !willShowHint;
        hintButton.setAttribute("aria-expanded", String(willShowHint));
        hintButton.textContent = willShowHint ? "Hide hint" : "Show hint";
    });
</script>
~~~

The `hidden` property and `aria-expanded` state are updated together, so the visible interface and its accessibility information agree.

## Calculate with values

JavaScript can calculate with numbers and store the result in a variable. Use the console to inspect a result while learning.

~~~js
const bookPrice = 12;
const notebookPrice = 4;
const itemCount = 3;
const total = bookPrice + notebookPrice * itemCount;

console.log("Order total:", total);
~~~

Multiplication happens before addition, so the result is `24`. Parentheses can make a different order clear:

~~~js
const groupedTotal = (bookPrice + notebookPrice) * itemCount;
console.log("Grouped total:", groupedTotal);
~~~

The result is `48` because both prices are added before multiplying by the item count.

You can also display a calculated result in the page:

~~~html
<label for="quantity">Number of notebooks</label>
<input id="quantity" type="number" min="1" value="1">
<button id="total-button" type="button">Calculate total</button>
<p id="total-output" aria-live="polite"></p>

<script>
    const quantityInput = document.querySelector("#quantity");
    const totalButton = document.querySelector("#total-button");
    const totalOutput = document.querySelector("#total-output");
    const pricePerNotebook = 4;

    totalButton.addEventListener("click", () => {
        const quantity = Number(quantityInput.value);

        if (!Number.isInteger(quantity) || quantity < 1) {
            totalOutput.textContent = "Enter a whole number greater than zero.";
            return;
        }

        totalOutput.textContent = `Total: $${quantity * pricePerNotebook}`;
    });
</script>
~~~

Input values are read as text, so `Number` converts the value before the calculation. The check prevents an empty, fractional, or less-than-one quantity from being treated as a valid order.

## Check a form before responding

JavaScript can check values and show a helpful message. HTML validation attributes such as `required` are still useful because they work without custom JavaScript.

~~~html
<form id="name-form">
    <label for="visitor-name">Your name</label>
    <input id="visitor-name" name="visitorName" required>
    <button type="submit">Continue</button>
</form>
<p id="form-message" aria-live="polite"></p>

<script>
    const nameForm = document.querySelector("#name-form");
    const visitorName = document.querySelector("#visitor-name");
    const formMessage = document.querySelector("#form-message");

    nameForm.addEventListener("submit", (event) => {
        event.preventDefault();

        const name = visitorName.value.trim();

        if (name === "") {
            formMessage.textContent = "Enter your name to continue.";
            visitorName.focus();
            return;
        }

        formMessage.textContent = `Welcome, ${name}.`;
    });
</script>
~~~

The form's submit event runs when the submit button is pressed. `preventDefault` stops the browser's normal form navigation so the example can respond on the current page. Real applications must also validate important data on the server.

## JavaScript and Java are different

JavaScript and Java are separate programming languages. They have different designs, tools, and common uses. Their names look similar, but knowing one does not mean that the other is the same language.

JavaScript was created in the 1990s for use in web browsers. Its language standard is called ECMAScript. Today JavaScript also runs in environments outside the browser, including server-side runtimes.

## Practice checks

1. Add a button and paragraph to a page. Make the button replace the paragraph text.
2. Explain what the DOM represents in a browser.
3. Select a heading with `querySelector` and change its `textContent`.
4. Add a button that toggles an `aria-pressed` value between `true` and `false`.
5. Read the `alt` attribute from an image with `getAttribute`.
6. Change a paragraph's `fontSize` after a button click.
7. Move several visual rules into a CSS class and toggle it with `classList`.
8. Make a button show and hide a hint with the `hidden` property.
9. Calculate the cost of four items priced at 7 each.
10. Read a number input and reject a value that is not a positive whole number.
11. Handle a form submission and display the trimmed name in a message.
12. Describe why `textContent` is a good choice for inserting plain text.
13. Name an HTML validation attribute and explain what it checks.
14. Explain why JavaScript and Java are not interchangeable terms.

## Exercises

1. Describe one task handled by HTML, one by CSS, and one by JavaScript.
2. Create a button that changes a page heading to a new message.
3. Add a second button that restores the heading's original message.
4. Update an image's `alt` attribute after a button click.
5. Change an element's background color using its `style` property.
6. Replace the direct style change with a CSS class and `classList.toggle`.
7. Build a hint control that updates both its visibility and `aria-expanded` state.
8. Calculate a subtotal from a price and quantity, then print it with `console.log`.
9. Add a quantity input and display its calculated total in a paragraph.
10. Handle a form's submit event and display a friendly message for a non-empty name.
11. Add a clear button that removes the message and returns focus to the input.
12. Write a short explanation of why client-side checks do not replace server-side validation.

## Coding challenges

### Challenge 1 - Reading mode switch

Create a reading card with a paragraph and a button. Each click should toggle a CSS class that increases the text size and line spacing. Update the button text and an `aria-pressed` attribute to match the current state.

### Challenge 2 - Small order calculator

Create a form with an item price and quantity. When submitted, calculate the total and show it on the same page. Handle blank, negative, and non-numeric values with a useful message. Keep the price and quantity as numbers during the calculation.

### Challenge 3 - Profile welcome panel

Create a form that asks for a person's name and favorite topic. On submission, prevent page navigation, trim both values, and show a welcome message. If either field is empty, explain which information is missing and focus the first incomplete field.

## Quick review

- Browser JavaScript can find and update page elements through the DOM.
- Use `textContent` to set plain text and attributes or properties to update element details.
- JavaScript can update styles directly, while CSS classes are useful for grouped visual changes.
- Event listeners connect a user action to a function.
- JavaScript can calculate values and validate input, while important data still needs server-side validation.

| [Previous: Give Web Pages Behavior with JavaScript](001-give-web-pages-behavior-with-javascript.md) | [Next: Connect JavaScript Files to HTML Pages](003-connect-javascript-files-to-html-pages.md) |
| --- | ---: |
## References

- [Introduction to events](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Events)
