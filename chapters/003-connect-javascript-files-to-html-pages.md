| [Previous: Make Web Pages Respond with JavaScript](002-make-web-pages-respond-with-javascript.md) | [Next: Choose How JavaScript Reports Results](004-choose-how-javascript-reports-results.md) |
| --- | ---: |

# 003 - Connect JavaScript Files to HTML Pages

**Course section:** JavaScript foundations  
**Prerequisites:** Chapters 001 and 002. Basic HTML elements and file paths are helpful.  
**Core idea:** A browser runs JavaScript when an HTML page loads a script, either written in the page or linked from a separate file.

## The script element connects HTML and JavaScript

The HTML `script` element tells the browser where JavaScript code is. For a small experiment, code can sit between an opening and closing `script` tag:

~~~html
<script>
    console.log("The browser ran this script.");
</script>
~~~

The browser processes scripts as it reads the page. Where a script appears affects when it runs and which page elements are already available.

JavaScript is the default language for a normal script element in HTML. You do not need to add `type="text/javascript"`.

~~~html
<script>
    const message = "JavaScript is ready.";
    console.log(message);
</script>
~~~

## Put a script in the head with defer

The `head` contains page information and references to resources. A script in the head can use `defer` so the browser downloads it while reading the HTML and runs it after the document has been parsed.

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Deferred Script</title>
    <script defer>
        const heading = document.querySelector("h1");
        heading.textContent = "The page is ready.";
    </script>
</head>
<body>
    <h1>Starting message</h1>
</body>
</html>
~~~

Because this example uses an inline script in the head, `defer` does not delay it in the same way that it does an external script. The heading does not exist yet when the inline code runs. This example is intentionally a mistake to recognize: move the inline script after the heading, or use an external script with `defer`.

Here is a working external version. Save the HTML as `index.html` and the JavaScript as `page.js` in the same folder.

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Deferred External Script</title>
    <script src="page.js" defer></script>
</head>
<body>
    <h1>Starting message</h1>
</body>
</html>
~~~

Contents of `page.js`:

~~~js
const heading = document.querySelector("h1");
heading.textContent = "The page is ready.";
~~~

The browser can fetch the file while it parses the page, then run it after the HTML has been parsed. The heading exists by the time `page.js` runs.

## Put a script near the end of the body

Another option is placing a script just before the closing `body` tag. The browser has already parsed the page elements above it when it reaches the script.

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Script Near the End</title>
</head>
<body>
    <h1>Welcome</h1>
    <p id="message">The script will update this paragraph.</p>

    <script>
        const message = document.querySelector("#message");
        message.textContent = "The browser found the paragraph.";
    </script>
</body>
</html>
~~~

This can work for a tiny page. A deferred external script in the head is often easier to keep consistent as a project grows.

## Put a script in the head without defer

An ordinary script in the head runs when the browser reaches it. It may run before the body has been parsed. If the code immediately searches for body elements, it might not find them.

~~~html
<head>
    <script>
        const heading = document.querySelector("h1");
        console.log(heading);
    </script>
</head>
~~~

If the heading comes later in the document, `heading` will be `null` at this point. A script that depends on elements should run after those elements exist. Use an external deferred script or place the script after the needed markup.

## Keep JavaScript in a separate file

For most learning projects, put JavaScript in a `.js` file and link it from the HTML. This separates behavior from content and makes the files easier to read.

~~~text
my-page/
    index.html
    script.js
~~~

Link the files with `src`:

~~~html
<script src="script.js" defer></script>
~~~

The path in `src` is resolved from the HTML file. If the JavaScript is in a folder called `scripts`, use:

~~~html
<script src="scripts/script.js" defer></script>
~~~

If the browser cannot find the file, check spelling, letter case, folder names, and the browser developer console. A path that works on one computer may fail elsewhere if it uses a computer-specific absolute location.

## An external script file contains JavaScript only

In `script.js`, write JavaScript directly. Do not add `script` tags to the external file.

~~~js
const pageTitle = document.querySelector("h1");

if (pageTitle) {
    pageTitle.textContent = "Loaded from a separate file.";
}
~~~

The `script` element belongs in the HTML file. Its `src` attribute points to the JavaScript file.

## Load more than one script

An HTML document can load multiple scripts. With deferred scripts, the browser executes them in document order after parsing the HTML.

~~~html
<script src="settings.js" defer></script>
<script src="app.js" defer></script>
~~~

In this example, `app.js` can use values created by `settings.js` because the deferred scripts run in order. For larger projects, JavaScript modules provide a more explicit way to share code. Modules come later in this course.

Avoid adding multiple copies of the same script by mistake. The same event listener or initialization code could run more than once.

## Understand async and defer at a glance

External scripts can use `defer` or `async` to change how downloading and execution relate to HTML parsing.

- With `defer`, the browser downloads the file while parsing and runs it after parsing. Deferred scripts keep their document order.
- With `async`, the browser downloads the file while parsing and runs it as soon as it is ready. Async scripts do not wait for parsing to finish, and their execution order is not guaranteed.
- With neither attribute, the browser pauses parsing to fetch and run the script when it reaches the script element.

For a beginner page that interacts with its HTML, `defer` is a reliable default. `async` is useful for independent scripts that do not rely on page order or on one another.

~~~html
<script src="app.js" defer></script>
<script src="analytics.js" async></script>
~~~

Choose one based on what the script needs to do. Do not add both attributes to the same script element.

## Use an inline event as a small demonstration

An event handler can be written as an HTML attribute, but keep this to a small demonstration. For normal project code, connect the event from JavaScript with `addEventListener`.

~~~html
<button type="button" onclick="alert('Button pressed')">Press</button>
~~~

The markup now contains both page structure and behavior. A separate script keeps those responsibilities easier to understand:

~~~html
<button id="press-button" type="button">Press</button>
<script src="script.js" defer></script>
~~~

~~~js
const pressButton = document.querySelector("#press-button");

pressButton.addEventListener("click", () => {
    console.log("Button pressed");
});
~~~

## Practice checks

1. Add a `script` element containing one `console.log` instruction.
2. Explain what the `src` attribute points to.
3. Create `index.html` and `script.js` in the same folder and connect them.
4. Move the JavaScript file into a `scripts` folder and update the path.
5. Explain why an ordinary script in the head may not find a heading in the body.
6. Add `defer` to an external script in the head and describe when it runs.
7. Move an inline script from the head to the end of the body and compare the result.
8. Remove the `defer` attribute and observe when an external script runs.
9. Add two deferred scripts and confirm their execution order with console messages.
10. Explain how `async` differs from `defer`.
11. Remove any `type="text/javascript"` attribute from a regular script element.
12. Check the browser developer console when a script path is misspelled.
13. Explain why an external `.js` file should not contain `script` tags.
14. Replace an inline `onclick` attribute with `addEventListener` in a separate file.

## Exercises

1. Build a complete HTML page that logs a message from an inline script.
2. Build the same page using a separate `script.js` file.
3. Use `defer` in the head and change a heading from the external script.
4. Put a script at the end of the body and update a paragraph above it.
5. Move the JavaScript into a subfolder and correct the relative path.
6. Add two external deferred scripts. Have each print a distinct message and note their order.
7. Create a page with a button and connect its click using `addEventListener` from an external file.
8. Intentionally misspell the script path, inspect the browser console, then fix the path.
9. Write a short example that shows why a script in the head can run before a body element exists.
10. Choose between `defer` and `async` for a script that must run after the page is parsed, and explain the choice.
11. Load an independent script with `async` and explain why it should not depend on another script's execution order.
12. Inspect an HTML example and separate its structure from its JavaScript behavior.

## Coding challenges

### Challenge 1 - Two-file welcome page

Create `index.html` and `script.js`. Link the script from the head with `defer`. The JavaScript should find a heading and a button, then update the heading when the button is clicked. Keep all JavaScript out of the HTML file.

### Challenge 2 - Script path explorer

Create an HTML page and put its JavaScript in a nested folder. Connect the file with the correct relative path. Add a paragraph that reports that the script loaded. Then deliberately change the path, use the developer console to identify the problem, and restore the correct path.

### Challenge 3 - Ordered startup

Create two external JavaScript files. Let the first define a short welcome message and let the second display it in the page. Load both with `defer` in the correct order. Then switch their order and explain what changed.

## Quick review

- The HTML `script` element runs inline JavaScript or loads a `.js` file with `src`.
- A regular script in the head can run before the body elements exist.
- A deferred external script runs after HTML parsing and preserves order with other deferred scripts.
- An async script runs as soon as it is ready, so it does not promise document order.
- Separate JavaScript files keep HTML structure and behavior easier to maintain.

| [Previous: Make Web Pages Respond with JavaScript](002-make-web-pages-respond-with-javascript.md) | [Next: Choose How JavaScript Reports Results](004-choose-how-javascript-reports-results.md) |
| --- | ---: |
## References

- [The script element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
