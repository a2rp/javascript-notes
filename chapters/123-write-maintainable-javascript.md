# Chapter 123 - Write Maintainable JavaScript

| Previous | Next |
| --- | --- |
| [Choose Clear JavaScript Naming Conventions](122-choose-clear-javascript-naming-conventions.md) | [Avoid Common JavaScript Mistakes](124-avoid-common-javascript-mistakes.md) |

Good habits help code stay understandable and reliable as a project grows. Prefer clear behavior and safe defaults over clever shortcuts.

## Use explicit declarations and small functions

Use `const` for bindings that do not need reassignment. Use `let` when they do. Avoid `var` in new code because its function scope and hoisting behavior can surprise beginners.

~~~js
function calculateArea(width, height) {
    return width * height;
}

const area = calculateArea(4, 6);
~~~

Give each function a focused purpose. A short name and a clear return value make it easier to test.

## Keep data and presentation separate

Use functions to calculate values, then render the result. When inserting text into a page, use `textContent` for plain text rather than treating user input as HTML.

~~~js
const message = document.querySelector("#message");
const userInput = "Hello <b>there</b>";
message.textContent = userInput;
~~~

This displays the input as text instead of parsing it as markup.

## Validate at system boundaries

Check data when it enters from a form, URL, storage, or server. Convert it deliberately and handle invalid states before using it.

~~~js
function readQuantity(rawValue) {
    const value = Number(rawValue);
    if (!Number.isInteger(value) || value < 0) {
        return { error: "Enter a non-negative whole quantity." };
    }
    return { value };
}
~~~

## Handle failures clearly

Catch errors when you can provide a useful recovery path. Avoid empty catch blocks and avoid showing technical stack details to ordinary users.

~~~js
async function loadCatalog() {
    try {
        const response = await fetch("/catalog.json");
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return await response.json();
    } catch (error) {
        console.error("Catalog request failed:", error);
        return [];
    }
}
~~~

## Avoid unsafe shortcuts

Do not use `eval()` to process data or build code from strings. Prefer JSON parsing for JSON and ordinary functions for behavior. Avoid unnecessary global variables because any script can accidentally overwrite them.

## Exercises with answers

1. **Why use `textContent` for plain user-provided text?**

   It treats the value as text instead of interpreting it as HTML markup.

2. **When should a catch block handle an error?**

   When it can recover, show a useful outcome, or add meaningful context. Otherwise the error should be allowed to reach an appropriate handler.

3. **Why avoid `eval()` for parsing JSON?**

   `JSON.parse()` directly parses JSON data and does not execute the text as JavaScript code.

### Coding challenge with solution

Write a safe helper that parses a JSON string and returns either its value or a clear error result.

~~~js
function parseJsonResult(text) {
    try {
        return { ok: true, value: JSON.parse(text) };
    } catch (error) {
        return { ok: false, message: "Provide valid JSON." };
    }
}

console.log(parseJsonResult('{"ready":true}'));
console.log(parseJsonResult("not json"));
~~~

| Previous | Next |
| --- | --- |
| [Choose Clear JavaScript Naming Conventions](122-choose-clear-javascript-naming-conventions.md) | [Avoid Common JavaScript Mistakes](124-avoid-common-javascript-mistakes.md) |
## References

- [JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
