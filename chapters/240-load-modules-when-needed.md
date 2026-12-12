| [Previous: Group Imports in a Namespace](239-group-imports-in-a-namespace.md) | [Next: Explore JavaScript Metaprogramming](241-explore-javascript-metaprogramming.md) |
| --- | ---: |

# 240 - Load Modules When Needed

**Course section:** Modules and metaprogramming  
**Prerequisites:** Chapters 223 to 239.  
**Core idea:** Dynamic `import()` loads a module at runtime and returns a Promise for its module namespace.

## Load after a user action

~~~js
async function openEditor() {
    const editorModule = await import("./editor.js");
    editorModule.startEditor();
}

document.querySelector("#open-editor").addEventListener("click", openEditor);
~~~

The module is requested when the function runs. The imported namespace exposes its exports, including a `default` property when present.

## Load conditionally

~~~js
async function loadLocale(language) {
    if (language === "fr") {
        return import("./locales/fr.js");
    }
    return import("./locales/en.js");
}
~~~

Dynamic import is an expression and can be used in functions or conditionals. Its specifier may be computed, subject to the environment's module resolution and bundler rules.

## Handle loading failures

~~~js
async function loadPanel() {
    try {
        const panel = await import("./panel.js");
        panel.show();
    } catch (error) {
        console.error("Could not load the panel", error);
    }
}
~~~

The returned Promise can reject if loading or module evaluation fails.

## Solved review

1. **What does `import()` return?** A Promise for a module namespace object.
2. **Can it be called conditionally?** Yes.
3. **How do you access a default export from its result?** Through the namespace's `.default` property.

## Solved exercise

Load a helper module and call its named export:

~~~js
import("./numbers.js").then((numbers) => console.log(numbers.double(6)));
~~~

Assuming `double` is exported, the result is `12`.

## Solved coding challenge

Load a feature only when its button is clicked, and show a readable failure:

~~~js
async function loadReports() {
    try {
        const reports = await import("./reports.js");
        reports.render();
    } catch {
        document.querySelector("#status").textContent = "Reports could not be loaded";
    }
}
~~~

This delays the module request until `loadReports` runs and keeps the page informed if loading fails.

| [Previous: Group Imports in a Namespace](239-group-imports-in-a-namespace.md) | [Next: Explore JavaScript Metaprogramming](241-explore-javascript-metaprogramming.md) |
| --- | ---: |
## References

- [Dynamic import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import)
