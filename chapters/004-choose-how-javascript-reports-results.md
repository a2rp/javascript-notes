| [Previous: Connect JavaScript Files to HTML Pages](003-connect-javascript-files-to-html-pages.md) | [Next: Write JavaScript with Clear Syntax](005-write-javascript-with-clear-syntax.md) |
| --- | ---: |

# 004 - Choose How JavaScript Reports Results

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 to 003. You should know how to connect a JavaScript file to an HTML page.  
**Core idea:** Choose an output method based on who needs to see the result and where they need to see it.

## Output can mean different things

JavaScript can show a result in the page, open a browser dialog, write a message to the developer console, or start the browser's print flow. These methods serve different purposes.

- Use a page element for information a visitor needs to read or interact with.
- Use `console.log` to inspect values while developing.
- Use `alert` only for a short demonstration or a simple blocking message.
- Use `document.write` only for a small experiment while the page is being created.
- Use `window.print` when the person should print the current page.

## Show a result in a page element

For ordinary text, find an element and set its `textContent` property.

~~~html
<h1>Daily total</h1>
<p id="result">The total will appear here.</p>

<script>
    const result = document.querySelector("#result");
    const morningCount = 8;
    const afternoonCount = 5;

    result.textContent = `Items completed: ${morningCount + afternoonCount}`;
</script>
~~~

The visitor sees the result as part of the page. `textContent` treats the value as text, so characters such as `<` and `>` are not parsed as HTML tags.

You can also select an element by its id with `getElementById`:

~~~js
const output = document.getElementById("result");
output.textContent = "The page is ready.";
~~~

`querySelector` accepts CSS selectors such as `#result` and `.notice`. `getElementById` accepts only an id name, without the `#` symbol.

## Use innerHTML only when you intend to insert markup

`innerHTML` reads or replaces the HTML inside an element. It can create elements from a string:

~~~html
<div id="summary"></div>

<script>
    const summary = document.querySelector("#summary");
    summary.innerHTML = "<strong>Complete</strong><br>All steps are finished.";
</script>
~~~

The browser interprets the string as HTML, so the word `Complete` becomes bold and the `br` element starts a new line. Use this only when you intentionally need markup and the content is trusted. Do not insert text supplied by a visitor with `innerHTML`, because the browser may treat it as active markup.

When you need to show a value as plain text, use `textContent`:

~~~js
const visitorText = "<img src=x onerror=alert('Unexpected code')>";
summary.textContent = visitorText;
~~~

This displays the characters as text instead of asking the browser to create an image element.

## Know the difference between text properties

`textContent` is a straightforward way to set or read an element's text. It includes text inside descendant elements, even if some of that text is hidden.

`innerText` represents text as it is rendered to a person, taking visibility and layout into account. For most simple output examples, `textContent` is predictable and works well.

~~~html
<p id="message">Hello <span>learner</span>.</p>

<script>
    const message = document.querySelector("#message");

    console.log(message.textContent);
    console.log(message.innerText);
</script>
~~~

In this example, both values include the visible words. If the span were hidden with CSS, the two properties could produce different results.

## Write a temporary result with document.write

`document.write` can place output into the document while it is still being parsed. It is useful for a quick experiment in a throwaway page:

~~~html
<h1>Quick calculation</h1>
<script>
    document.write(12 + 7);
</script>
~~~

The number appears where the script runs. This method is not a good way to update a finished page. If called after the page has loaded, it can replace the entire document and remove the page content.

~~~html
<h1>This heading is on the page.</h1>
<button id="replace-page" type="button">Run document.write</button>

<script>
    const replacePageButton = document.querySelector("#replace-page");

    replacePageButton.addEventListener("click", () => {
        document.write("The original page has been replaced.");
    });
</script>
~~~

Try this only in a temporary file so you can see what happens. For normal interactions, update a selected page element instead.

## Show a browser alert

`alert` opens a browser dialog with a message. The `window` prefix is optional in a browser:

~~~js
window.alert("Your changes have been saved.");
~~~

This is equivalent to:

~~~js
alert("Your changes have been saved.");
~~~

An alert pauses interaction with the page until the person dismisses it. Use it sparingly for learning examples. A message inside the page gives people more context and does not interrupt their reading.

## Send information to the developer console

`console.log` prints values in the browser developer tools, not in the visible page.

~~~js
const product = "Notebook";
const quantity = 3;

console.log("Product:", product);
console.log("Quantity:", quantity);
console.log("Value:", quantity * 4);
~~~

You can log strings, numbers, variables, and results of expressions. Use the console to check what a script is doing while you build and debug.

~~~js
const chaptersRead = 4;
const chaptersTotal = 10;
const progress = chaptersRead / chaptersTotal * 100;

console.log(`Progress: ${progress}%`);
~~~

The console is for development. A visitor may never open it, so do not put essential instructions or results there if they need to appear in the interface.

## Open the browser print dialog

JavaScript does not send a page directly to a printer. In a browser, `window.print()` opens the print dialog for the current document.

~~~html
<h1>Reading list</h1>
<ul>
    <li>Review variables</li>
    <li>Practice page output</li>
</ul>
<button id="print-page" type="button">Print this list</button>

<script>
    const printButton = document.querySelector("#print-page");

    printButton.addEventListener("click", () => {
        window.print();
    });
</script>
~~~

The person can choose a printer, save the page as a PDF, or cancel. A button should make its purpose clear before opening the dialog.

## Pick an output method

Use the destination as your guide:

| Goal | Suitable method |
| --- | --- |
| Show a message to a visitor | Set a page element's `textContent` |
| Create a small trusted markup fragment | Set an element's `innerHTML` carefully |
| Inspect a value while developing | `console.log` |
| Demonstrate a blocking message | `alert` |
| Experiment while a document is being parsed | `document.write` in a throwaway example |
| Let a visitor print the current page | `window.print` |

When unsure, put visitor-facing information in the page and use `textContent` for plain text.

## Practice checks

1. Show a calculated number in a paragraph with `textContent`.
2. Find an element with `getElementById` and update its message.
3. Find the same element with `querySelector` and compare the selector syntax.
4. Explain what a browser does with a value assigned to `innerHTML`.
5. Display the literal text `<strong>Done</strong>` without creating a bold element.
6. Compare `textContent` and `innerText` on a paragraph with a hidden child.
7. Use `document.write` in a temporary page while the document is loading.
8. Try calling `document.write` after the page has loaded and describe the result.
9. Show a short message with `alert` and note how it interrupts the page.
10. Log a variable and a calculation in the developer console.
11. Explain why `console.log` is not a replacement for a visible page message.
12. Add a button that opens the browser print dialog.
13. Choose an output method for a visitor's form result and explain why.
14. Identify which output methods should be limited to experiments or development.

## Exercises

1. Build a page with a number and show its double in a paragraph.
2. Display two separate values in two different page elements.
3. Create a trusted markup fragment with `innerHTML` and explain why it is markup.
4. Take a string containing angle brackets and display it safely as plain text.
5. Log a person's name, favorite topic, and a sentence containing both values.
6. Use an alert to show a short greeting after a button click.
7. Create a temporary page that writes a heading with `document.write` while loading.
8. Create a separate test page to observe what a late `document.write` does.
9. Add a print button to a page containing a short checklist.
10. Add a message container to a simple form and show a result there instead of in the console.
11. Describe one situation where an alert would be disruptive.
12. Make a small comparison chart of output method, audience, and best use.

## Coding challenges

### Challenge 1 - Mini receipt

Create a page with a product name, unit price, and quantity stored in JavaScript variables. Calculate the total and display a simple receipt in the page. Use `textContent` for plain text and `console.log` to inspect the total while developing.

### Challenge 2 - Safe message preview

Create a text input, a preview button, and an output paragraph. When the button is pressed, show the entered value as plain text. Test the input with angle brackets and confirm that the browser displays the characters instead of interpreting them as markup.

### Challenge 3 - Printable study card

Create a study card with a title, three key facts, and a print button. The button should call `window.print`. Add a brief note explaining that the browser opens a dialog and the person decides whether to print or save a PDF.

## Quick review

- Use `textContent` for plain visitor-facing text.
- `innerHTML` interprets a string as markup, so only use it with trusted content when markup is needed.
- `document.write` is for temporary experiments and can replace a loaded page.
- `alert` interrupts interaction, while `console.log` is mainly useful during development.
- `window.print` opens the browser's print dialog for the current page.

| [Previous: Connect JavaScript Files to HTML Pages](003-connect-javascript-files-to-html-pages.md) | [Next: Write JavaScript with Clear Syntax](005-write-javascript-with-clear-syntax.md) |
| --- | ---: |
## References

- [Console API](https://developer.mozilla.org/en-US/docs/Web/API/Console)
