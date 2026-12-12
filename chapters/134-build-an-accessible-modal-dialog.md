# Chapter 134 - Build an Accessible Modal Dialog

| Previous | Next |
| --- | --- |
| [Build a Personal Task List](133-build-a-personal-task-list.md) | [Build a Form with Friendly Validation](135-build-a-form-with-friendly-validation.md) |

Build a modal that opens from a button and closes with a close control or the Escape key. The native `<dialog>` element provides keyboard and focus behavior that would otherwise take extra work to implement.

## Complete working example

Save this as `index.html` and open it in a browser.

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Modal Dialog</title>
    <style>
        body { font: 1rem system-ui, sans-serif; margin: 3rem auto; max-width: 42rem; padding: 1rem; }
        dialog { border: 0; border-radius: 0.75rem; box-shadow: 0 1rem 3rem #0005; max-width: 32rem; padding: 1.5rem; }
        dialog::backdrop { background: #101820aa; }
        button { cursor: pointer; font: inherit; padding: 0.6rem 1rem; }
    </style>
</head>
<body>
    <main>
        <h1>Studio Notes</h1>
        <p>Open the note to read the details.</p>
        <button id="open-dialog" type="button">Open note</button>
    </main>

    <dialog id="note-dialog" aria-labelledby="dialog-title">
        <h2 id="dialog-title">A small reminder</h2>
        <p>Clear steps make a complicated task easier to begin.</p>
        <form method="dialog">
            <button id="close-dialog">Close note</button>
        </form>
    </dialog>

    <script>
        const openButton = document.querySelector("#open-dialog");
        const dialog = document.querySelector("#note-dialog");

        openButton.addEventListener("click", () => {
            dialog.showModal();
        });

        dialog.addEventListener("close", () => {
            openButton.focus();
        });
    </script>
</body>
</html>
~~~

`showModal()` opens the dialog in modal mode. A form with `method="dialog"` closes it. The dialog can also be dismissed with Escape. When it closes, focus returns to the opener.

## Modal and non-modal dialogs

`showModal()` places the dialog above the rest of the page and makes the rest of the document inert while it is open. `show()` opens a non-modal dialog, so the page behind it remains interactive. Choose based on whether the user must respond before continuing.

## Exercises with answers

1. **Which method opens a dialog as a modal?**

   `dialog.showModal()`.

2. **How can a user close a native dialog with the keyboard?**

   Press Escape, which dispatches a cancel action and closes the dialog by default.

3. **Why label the dialog with `aria-labelledby`?**

   It gives assistive technology a readable name for the dialog using its heading.

### Coding challenge with solution

Close the modal when the user clicks the backdrop, but keep clicks inside the dialog from closing it.

~~~js
dialog.addEventListener("click", (event) => {
    if (event.target === dialog) {
        dialog.close();
    }
});
~~~

The dialog element itself is the backdrop click target when the user clicks outside its content. Test this behavior with keyboard and pointer input.

| Previous | Next |
| --- | --- |
| [Build a Personal Task List](133-build-a-personal-task-list.md) | [Build a Form with Friendly Validation](135-build-a-form-with-friendly-validation.md) |
## References

- [HTML dialog element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog)
