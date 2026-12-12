# Chapter 162 - Use Browser Dialogs Carefully

| Previous | Next |
| --- | --- |
| [Read Browser Capabilities](161-read-browser-capabilities.md) | [Work with Browser Cookies](163-work-with-browser-cookies.md) |

Browsers provide three simple modal dialogs: `alert()`, `confirm()`, and `prompt()`. They pause page interaction and their appearance is controlled by the browser, so they suit small demonstrations or rare confirmations rather than regular application interfaces.

## Alert

~~~js
window.alert("Your changes were saved.");
~~~

An alert has no useful return value. It tells the user something and waits for dismissal.

## Confirm

`confirm()` returns `true` for OK and `false` for Cancel or dismissal.

~~~js
const shouldDelete = window.confirm("Delete this draft?");
if (shouldDelete) {
    console.log("Delete the draft.");
} else {
    console.log("Keep the draft.");
}
~~~

## Prompt

`prompt()` returns the entered string or `null` if canceled. An empty string is different from `null`.

~~~js
const answer = window.prompt("What should we call this list?");
if (answer === null) {
    console.log("Prompt canceled.");
} else if (answer.trim() === "") {
    console.log("No name entered.");
} else {
    console.log(`List name: ${answer.trim()}`);
}
~~~

For a styled or accessible workflow, use an HTML `<dialog>` with clear labels, keyboard behavior, focus management, and a cancel action.

## Exercises with answers

1. **What does `confirm()` return when the visitor accepts?** `true`.
2. **How can you tell Cancel apart from an empty prompt response?** Cancel returns `null`; an accepted empty value is `""`.
3. **Why avoid frequent browser dialogs?** They block the page and provide little control over appearance and flow.

### Coding challenge with solution

Ask whether a user wants to leave a practice page and handle both outcomes.

~~~js
const leaveButton = document.querySelector("#leave-practice");
const leaveStatus = document.querySelector("#leave-status");

leaveButton.addEventListener("click", () => {
    const accepted = window.confirm("Leave this practice page?");
    leaveStatus.textContent = accepted
        ? "You chose to leave."
        : "You can continue practicing.";
});
~~~

| Previous | Next |
| --- | --- |
| [Read Browser Capabilities](161-read-browser-capabilities.md) | [Work with Browser Cookies](163-work-with-browser-cookies.md) |
## References

- [Window alert()](https://developer.mozilla.org/en-US/docs/Web/API/Window/alert)
