# Chapter 142 - Validate Form Values with JavaScript

| Previous | Next |
| --- | --- |
| [Change Page Styles with JavaScript](141-change-page-styles-with-javascript.md) | [Animate an Element with JavaScript](143-animate-an-element-with-javascript.md) |

Form validation checks whether submitted values meet the rules your page needs. HTML provides useful built-in constraints, and JavaScript can add behavior or custom messages.

## Start with HTML constraints

~~~html
<form id="signup-form">
    <label for="email">Email</label>
    <input id="email" name="email" type="email" required>

    <label for="age">Age</label>
    <input id="age" name="age" type="number" min="13" max="120" required>

    <button type="submit">Continue</button>
</form>
<p id="status" role="status" aria-live="polite"></p>
~~~

The browser can check `required`, input types, ranges, lengths, and patterns. These rules improve the user experience, but they do not replace server-side validation.

## Use the Constraint Validation API

~~~js
const form = document.querySelector("#signup-form");
const status = document.querySelector("#status");

form.addEventListener("submit", (event) => {
    event.preventDefault();

    if (!form.checkValidity()) {
        form.reportValidity();
        status.textContent = "Review the fields and try again.";
        return;
    }

    status.textContent = "The form is ready to submit.";
});
~~~

`checkValidity()` returns a boolean. `reportValidity()` also asks the browser to display its validation feedback.

## Add custom validation

~~~html
<label for="handle">Handle</label>
<input id="handle" name="handle" required>
~~~

~~~js
const handle = document.querySelector("#handle");

handle.addEventListener("input", () => {
    const value = handle.value.trim();
    handle.setCustomValidity(value.length < 3 ? "Use at least three characters." : "");
});
~~~

An empty custom validity message clears the custom error. Keep messages specific and provide a clear path to correct the value.

## Validate on the server too

Client-side checks can be skipped or changed by the person using the browser. The server must validate important rules again before accepting or storing submitted data.

## Exercises with answers

1. **What does the `required` attribute do?**

   It prevents an empty value from passing the browser's built-in constraint check.

2. **How do `checkValidity()` and `reportValidity()` differ?**

   Both check validity. `reportValidity()` also asks the browser to show feedback.

3. **Why repeat validation on the server?**

   Client-side code is controlled by the user and can be bypassed.

### Coding challenge with solution

Require a password of at least eight characters and a number, using a custom message.

~~~html
<label for="password">Password</label>
<input id="password" type="password" required minlength="8">
~~~

~~~js
const password = document.querySelector("#password");

password.addEventListener("input", () => {
    const hasNumber = /\d/.test(password.value);
    const valid = password.value.length >= 8 && hasNumber;
    password.setCustomValidity(valid ? "" : "Use at least eight characters and one number.");
});
~~~

| Previous | Next |
| --- | --- |
| [Change Page Styles with JavaScript](141-change-page-styles-with-javascript.md) | [Animate an Element with JavaScript](143-animate-an-element-with-javascript.md) |
## References

- [HTMLInputElement.checkValidity()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/checkValidity)
