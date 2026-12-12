# Chapter 176 - Store Browser Data with Web Storage

| Previous | Next |
| --- | --- |
| [Handle Mouse, Pen, and Touch with Pointer Events](175-handle-mouse-pen-and-touch-with-pointer-events.md) | [Validate Input with the Validation API](177-validate-input-with-the-validation-api.md) |

The Web Storage API stores string key-value pairs for the current origin. `localStorage` persists across browser sessions. `sessionStorage` is scoped to a page session and usually clears when that tab session ends.

## Save simple values

~~~js
localStorage.setItem("theme", "dark");
const theme = localStorage.getItem("theme");
localStorage.removeItem("theme");
~~~

`getItem()` returns `null` when a key is missing. Storage values are strings, so convert numbers when reading them.

~~~js
const storedCount = localStorage.getItem("visit-count");
const count = Number(storedCount ?? 0);
localStorage.setItem("visit-count", String(count + 1));
~~~

## Store structured data

Serialize plain data as JSON and parse it when reading. Stored text can be malformed or outdated, so handle errors and defaults.

~~~js
const preferences = { theme: "dark", fontSize: 18 };
localStorage.setItem("preferences", JSON.stringify(preferences));

function readPreferences() {
    try {
        const text = localStorage.getItem("preferences");
        return text ? JSON.parse(text) : { theme: "light", fontSize: 16 };
    } catch {
        return { theme: "light", fontSize: 16 };
    }
}
~~~

Storage may be disabled or full, so writes can throw. Do not store passwords, secret tokens, or sensitive personal information in script-readable storage. Same-origin scripts can access it.

## Storage events

The `storage` event can inform another same-origin document when `localStorage` changes. It does not fire in the document that performed the change.

~~~js
window.addEventListener("storage", (event) => {
    if (event.key === "theme") console.log(`Theme changed to ${event.newValue}`);
});
~~~

## Exercises with answers

1. **Which storage persists after closing and reopening the browser?** `localStorage`, subject to browser settings and site data clearing.
2. **What type does `getItem()` return?** A string or `null`.
3. **Does `storage` fire in the same document that made the update?** No, it fires in other relevant same-origin documents.

### Coding challenge with solution

Build a persistent theme toggle with a safe read and write.

~~~js
const themeButton = document.querySelector("#theme-toggle");

function readTheme() {
    try {
        return localStorage.getItem("theme") === "dark" ? "dark" : "light";
    } catch {
        return "light";
    }
}

function applyTheme(theme) {
    document.documentElement.dataset.theme = theme;
    themeButton.textContent = `Use ${theme === "dark" ? "light" : "dark"} theme`;
}

applyTheme(readTheme());
themeButton.addEventListener("click", () => {
    const nextTheme = document.documentElement.dataset.theme === "dark" ? "light" : "dark";
    try {
        localStorage.setItem("theme", nextTheme);
    } catch {
        // Keep the current page usable even when storage is unavailable.
    }
    applyTheme(nextTheme);
});
~~~

| Previous | Next |
| --- | --- |
| [Handle Mouse, Pen, and Touch with Pointer Events](175-handle-mouse-pen-and-touch-with-pointer-events.md) | [Validate Input with the Validation API](177-validate-input-with-the-validation-api.md) |
## References

- [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
