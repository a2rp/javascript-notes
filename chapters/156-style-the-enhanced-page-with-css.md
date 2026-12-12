# Chapter 156 - Style the Enhanced Page with CSS

| Previous | Next |
| --- | --- |
| [Add JavaScript-Powered Features](155-add-javascript-powered-features.md) | [Understand the Browser Window](157-understand-the-browser-window.md) |

Keep visual rules in CSS and let JavaScript update state through classes, attributes, and semantic markup. This makes styling reusable and keeps behavior code focused.

## Use classes for visual states

~~~html
<button id="toggle-details" aria-expanded="false" aria-controls="details">Show details</button>
<section id="details" hidden>
    <p>More information is available here.</p>
</section>
~~~

~~~css
.notice {
    border: 1px solid #52647a;
    padding: 1rem;
}

.notice.is-highlighted {
    border-color: #167a55;
    background: #e8f6ef;
}
~~~

~~~js
const toggleDetails = document.querySelector("#toggle-details");
const details = document.querySelector("#details");

toggleDetails.addEventListener("click", () => {
    const willOpen = details.hidden;
    details.hidden = !willOpen;
    toggleDetails.setAttribute("aria-expanded", String(willOpen));
    toggleDetails.textContent = willOpen ? "Hide details" : "Show details";
});
~~~

Use CSS classes for design states such as `.is-active`. Use semantic attributes such as `hidden` and `aria-expanded` when they describe actual interface state. Do not use style changes as the only way to communicate meaning.

## Respect user preferences

Use CSS media queries such as `prefers-reduced-motion` to adapt animation. Avoid inserting large style strings from JavaScript when a class can represent the state.

~~~css
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        scroll-behavior: auto !important;
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
    }
}
~~~

## Exercises with answers

1. **Where should reusable visual rules live?** In CSS.
2. **How can JavaScript apply a visual state?** Add or remove a class with `classList`.
3. **What does `aria-expanded` communicate?** Whether a controlled section is currently expanded.

### Coding challenge with solution

Toggle a highlight state on a notice and keep the button label in sync.

~~~html
<button id="highlight-toggle" aria-pressed="false">Highlight notice</button>
<p id="notice" class="notice">Review the key idea before continuing.</p>
~~~

~~~css
.notice.is-highlighted {
    outline: 3px solid #167a55;
    background: #e8f6ef;
}
~~~

~~~js
const highlightToggle = document.querySelector("#highlight-toggle");
const notice = document.querySelector("#notice");

highlightToggle.addEventListener("click", () => {
    const isHighlighted = notice.classList.toggle("is-highlighted");
    highlightToggle.setAttribute("aria-pressed", String(isHighlighted));
    highlightToggle.textContent = isHighlighted ? "Remove highlight" : "Highlight notice";
});
~~~

| Previous | Next |
| --- | --- |
| [Add JavaScript-Powered Features](155-add-javascript-powered-features.md) | [Understand the Browser Window](157-understand-the-browser-window.md) |
## References

- [CSS styling basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
