| [All chapters](./) | [Next: Make Web Pages Respond with JavaScript](002-make-web-pages-respond-with-javascript.md) |
| --- | ---: |

# 001 - Give Web Pages Behavior with JavaScript

**Course section:** JavaScript foundations  
**Prerequisites:** Basic familiarity with HTML is helpful. No previous JavaScript experience is needed.  
**Core idea:** JavaScript is a programming language that can respond to events, work with information, and update what a web page does.

## HTML, CSS, and JavaScript have different jobs

A web page often combines three technologies:

- HTML describes the page structure and content.
- CSS controls visual presentation and layout.
- JavaScript describes behavior and program logic.

For example, HTML can provide a button, CSS can make it look like a button, and JavaScript can decide what should happen when it is pressed.

## JavaScript runs in different environments

A browser includes a JavaScript engine, so you can start learning without downloading a separate JavaScript language package. The browser also provides Web APIs for working with the page, events, timers, and network requests.

JavaScript can also run outside a browser in environments such as Node.js. The language is still JavaScript, but browser-only features such as the document object are not automatically available there.

JavaScript and Java are different programming languages despite their similar names.

## Run a first instruction

The browser developer console is a quick place to try a small expression:

~~~js
console.log("Hello from JavaScript");
console.log(2 + 3);
~~~

console.log writes values to the console. It is useful for seeing what a program is doing while you learn and debug.

## Give a page a response

The following small page changes its message when the button is activated.

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>First JavaScript Response</title>
    <script src="script.js" defer></script>
</head>
<body>
    <h1>Welcome</h1>
    <p id="message">Press the button to update this message.</p>
    <button id="message-button" type="button">Show a message</button>
</body>
</html>
~~~

Create a file named script.js beside the HTML file:

~~~js
const message = document.querySelector("#message");
const button = document.querySelector("#message-button");

button.addEventListener("click", () => {
    message.textContent = "Your first interaction is working.";
});
~~~

The browser reads the HTML, finds the external script, and runs it after parsing the page because the script uses defer. The JavaScript finds two page elements, waits for a click, then changes the paragraph text.

## Use JavaScript for behavior

JavaScript can do more than react to clicks. A program can store values, make decisions, repeat work, organize reusable instructions, respond to forms, and communicate with services. Later chapters will introduce these ideas in small steps.

Keep the responsibilities clear. Use HTML for meaningful content, CSS for appearance, and JavaScript for behavior that needs logic or interaction.

## Use the browser console

Open your browser's developer tools and choose the Console panel. Try these instructions one at a time:

~~~js
console.log("Practice makes progress");
console.log(10 * 4);
console.log("A total:", 10 + 4);
~~~

The console displays information for the person developing the page. It does not add visible content to the web page. To update a page, your code needs to work with the document and its elements.

## Change text safely

For plain text, use textContent:

~~~js
const heading = document.querySelector("h1");
heading.textContent = "A new heading";
~~~

textContent treats the value as text. Avoid inserting untrusted input with innerHTML because it asks the browser to interpret the value as markup. Later lessons will explore page updates and safer handling of user input in more depth.

## Try a separate JavaScript file

A separate .js file keeps behavior out of the HTML structure.

~~~html
<script src="script.js" defer></script>
~~~

The src attribute points to the JavaScript file. The defer attribute lets the browser parse the HTML before running the script. Keep the path and filename accurate. If the browser cannot find the file, check the page's developer console and network panel.

## First practice checks

1. Create an HTML file and a separate JavaScript file in the same folder.
2. Add the script element with src and defer inside the document head.
3. Write one console.log instruction in the JavaScript file.
4. Open the HTML file in a browser and inspect the console.
5. Add a button and a paragraph with unique ids.
6. Select both elements with querySelector.
7. Add a click event listener to the button.
8. Change the paragraph with textContent.
9. Change the message and reload the page.
10. Rename the JavaScript file, then read the browser error and fix the path.
11. Add a second console.log instruction with a calculation.
12. Describe which parts of the example are HTML and which are JavaScript.

## Exercises

1. In your own words, describe what JavaScript does on an interactive page.
2. Name the roles of HTML, CSS, and JavaScript.
3. Run a text message in the browser console.
4. Print the result of adding two numbers.
5. Create a page with one heading, one paragraph, and one button.
6. Connect a separate JavaScript file with defer.
7. Select the paragraph by its id.
8. Make a button click update the paragraph text.
9. Change the message to include your name.
10. Move the script tag into the body and compare how defer changes the page-loading behavior.
11. Explain why console output is not the same as visible page content.
12. Explain why JavaScript and Java are not interchangeable names.

## Coding challenges

### Challenge 1 - Welcome switch

Create a page with a heading and a button. When pressed, change the heading from "Welcome" to "Let's learn JavaScript" using a separate script file.

### Challenge 2 - About this page

Create a paragraph and two buttons. One button displays a short message about the page. The other restores the original message. Use textContent and addEventListener.

### Challenge 3 - Three-part page

Build a small page with a title, short description, and one interactive control. Use HTML for structure, CSS for appearance, and JavaScript for the response. Add a console.log message that helps you confirm the script loaded.

## Quick review

- JavaScript adds program logic and behavior to a page.
- Browsers run JavaScript and provide browser-specific Web APIs.
- The developer console is useful for quick experiments and debugging.
- Use a separate script file with defer for a simple beginner page.
- Use textContent when inserting plain text into the document.

| [All chapters](./) | [Next: Make Web Pages Respond with JavaScript](002-make-web-pages-respond-with-javascript.md) |
| --- | ---: |
## References

- [JavaScript overview](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
