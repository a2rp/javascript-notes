# Chapter 154 - Enhance Progressively with JavaScript

| Previous | Next |
| --- | --- |
| [Build with HTML First](153-build-with-html-first.md) | [Add JavaScript-Powered Features](155-add-javascript-powered-features.md) |

Progressive enhancement starts with content and controls that work on their own, then adds optional capabilities. The basic task should remain available if the enhancement fails or JavaScript is unavailable.

## Keep a working baseline

A form can submit to a server with ordinary HTML. JavaScript can intercept it for immediate feedback, while the form's action remains a fallback.

~~~html
<form id="signup" action="/signup" method="post">
    <label for="email">Email</label>
    <input id="email" name="email" type="email" required>
    <button type="submit">Join</button>
    <p id="status" aria-live="polite"></p>
</form>
~~~

~~~js
const signup = document.querySelector("#signup");
const status = document.querySelector("#status");

signup.addEventListener("submit", (event) => {
    if (!signup.reportValidity()) return;
    event.preventDefault();
    status.textContent = "Your form is ready to be sent.";
    // A real client-side flow would send the values to its service here.
});
~~~

The browser performs native constraint validation. A production client-side submission also needs a real request and server-side validation. Client checks never replace server validation.

## Detect capability, not browser identity

Check for the feature the enhancement needs instead of guessing from a browser name.

~~~js
if ("IntersectionObserver" in window) {
    // Initialize a visibility enhancement.
} else {
    // Keep all content visible and usable.
}
~~~

Enhancements should not hide essential content or block a basic action if a feature is unavailable.

## Exercises with answers

1. **What should be built first?** A useful working baseline with HTML.
2. **Does client-side validation replace server validation?** No. The server must validate submitted data too.
3. **What should capability detection test?** Whether the needed API or feature exists.

### Coding challenge with solution

Show an immediate confirmation after valid form submission while retaining a normal form action as fallback.

~~~html
<form id="feedback" action="/feedback" method="post">
    <label for="note">Feedback</label>
    <textarea id="note" name="note" required minlength="5"></textarea>
    <button type="submit">Send feedback</button>
    <p id="feedback-status" aria-live="polite"></p>
</form>
~~~

~~~js
const feedback = document.querySelector("#feedback");
const feedbackStatus = document.querySelector("#feedback-status");

feedback.addEventListener("submit", (event) => {
    if (!feedback.reportValidity()) return;
    event.preventDefault();
    feedbackStatus.textContent = "Thanks. Your feedback is ready to send.";
});
~~~

| Previous | Next |
| --- | --- |
| [Build with HTML First](153-build-with-html-first.md) | [Add JavaScript-Powered Features](155-add-javascript-powered-features.md) |
## References

- [Progressive enhancement](https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement)
