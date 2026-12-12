# Chapter 177 - Validate Input with the Validation API

| Previous | Next |
| --- | --- |
| [Store Browser Data with Web Storage](176-store-browser-data-with-web-storage.md) | [Run Background Work with Web Workers](178-run-background-work-with-web-workers.md) |

HTML constraints such as `required`, `min`, `max`, `minlength`, and input `type` provide built-in validation. The Constraint Validation API lets JavaScript check these rules and add a custom message.

## Check validity

`checkValidity()` returns a boolean. `reportValidity()` also asks the browser to present its validation feedback.

~~~html
<label for="quantity">Quantity from 1 to 12</label>
<input id="quantity" type="number" min="1" max="12" required>
<button id="check-quantity" type="button">Check</button>
<p id="quantity-status" aria-live="polite"></p>
~~~

~~~js
const quantity = document.querySelector("#quantity");
document.querySelector("#check-quantity").addEventListener("click", () => {
    document.querySelector("#quantity-status").textContent = quantity.checkValidity()
        ? "Quantity is valid."
        : quantity.validationMessage;
});
~~~

`validity` exposes details such as `valueMissing`, `rangeUnderflow`, `rangeOverflow`, `typeMismatch`, and `patternMismatch`.

## Set a custom message

Call `setCustomValidity()` with an explanation when invalid and an empty string when valid again. A non-empty custom message keeps the field invalid.

~~~js
const username = document.querySelector("#username");
username.addEventListener("input", () => {
    username.setCustomValidity(username.value.trim().length < 3
        ? "Enter at least three non-space characters."
        : "");
});
~~~

Always validate on the server too. Browser validation improves feedback but can be bypassed.

## Exercises with answers

1. **What does `checkValidity()` return?** `true` when the control satisfies its constraints, otherwise `false`.
2. **How do you clear a custom error?** Call `setCustomValidity("")`.
3. **Does browser validation replace server validation?** No.

### Coding challenge with solution

Validate that a number is between 10 and 50 and show a helpful response.

~~~html
<label for="score">Score</label>
<input id="score" type="number" min="10" max="50" required>
<button id="submit-score" type="button">Submit score</button>
<p id="score-feedback" aria-live="polite"></p>
~~~

~~~js
const score = document.querySelector("#score");
const scoreFeedback = document.querySelector("#score-feedback");

document.querySelector("#submit-score").addEventListener("click", () => {
    if (!score.checkValidity()) {
        score.reportValidity();
        scoreFeedback.textContent = score.validationMessage;
        return;
    }
    scoreFeedback.textContent = `Accepted score: ${score.value}`;
});
~~~

| Previous | Next |
| --- | --- |
| [Store Browser Data with Web Storage](176-store-browser-data-with-web-storage.md) | [Run Background Work with Web Workers](178-run-background-work-with-web-workers.md) |
## References

- [Constraint validation API](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation)
