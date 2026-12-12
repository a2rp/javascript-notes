# Chapter 131 - Build a Click Counter

| Previous | Next |
| --- | --- |
| [Understand JavaScript Operator Precedence](130-understand-javascript-operator-precedence.md) | [Build a Button Event Lab](132-build-a-button-event-lab.md) |

Build a small counter with buttons to increase, decrease, and reset a number. The project practices variables, functions, DOM selection, and click events.

## Plan the interface

The page needs a heading, a visible count, and three buttons. Give each button a clear accessible name and announce count changes politely with `aria-live`.

## Complete working example

Save this as `index.html` and open it in a browser.

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Click Counter</title>
    <style>
        body { font: 1.1rem system-ui, sans-serif; margin: 3rem auto; max-width: 32rem; padding: 1rem; }
        .counter { align-items: center; display: flex; gap: 1rem; }
        output { font-size: 2rem; min-width: 3ch; text-align: center; }
        button { cursor: pointer; font: inherit; padding: 0.6rem 1rem; }
    </style>
</head>
<body>
    <main>
        <h1>Click Counter</h1>
        <p>Use the controls to change the count.</p>
        <div class="counter">
            <button id="decrease" type="button" aria-label="Decrease count">-</button>
            <output id="count" aria-live="polite">0</output>
            <button id="increase" type="button" aria-label="Increase count">+</button>
        </div>
        <p><button id="reset" type="button">Reset</button></p>
    </main>
    <script>
        const countOutput = document.querySelector("#count");
        const increaseButton = document.querySelector("#increase");
        const decreaseButton = document.querySelector("#decrease");
        const resetButton = document.querySelector("#reset");
        let count = 0;

        function renderCount() {
            countOutput.textContent = String(count);
        }

        increaseButton.addEventListener("click", () => {
            count += 1;
            renderCount();
        });

        decreaseButton.addEventListener("click", () => {
            count -= 1;
            renderCount();
        });

        resetButton.addEventListener("click", () => {
            count = 0;
            renderCount();
        });
    </script>
</body>
</html>
~~~

The JavaScript value is the source of truth. Each handler changes the number and calls `renderCount()` to update the page.

## Exercises with answers

1. **What stores the current count?**

   The `count` variable.

2. **Why is `textContent` used to display it?**

   The count is plain text, so `textContent` inserts it without parsing HTML.

3. **What does `aria-live="polite"` help with?**

   It lets assistive technology announce the changed count without interrupting the current speech.

### Coding challenge with solution

Add a button that increases the count by five.

~~~html
<button id="add-five" type="button">Add five</button>
~~~

~~~js
const addFiveButton = document.querySelector("#add-five");

addFiveButton.addEventListener("click", () => {
    count += 5;
    renderCount();
});
~~~

Place the button with the other controls and add its listener after selecting it.

| Previous | Next |
| --- | --- |
| [Understand JavaScript Operator Precedence](130-understand-javascript-operator-precedence.md) | [Build a Button Event Lab](132-build-a-button-event-lab.md) |
## References

- [EventTarget.addEventListener()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
