| [Previous: Use the Promise Reference](235-use-the-promise-reference.md) | [Next: Export Values from a Module](237-export-values-from-a-module.md) |
| --- | ---: |

# 236 - Organize Code with JavaScript Modules

**Course section:** Modules and metaprogramming  
**Prerequisites:** Chapters 102 to 104 and 223 to 235. You should know files, functions, and asynchronous loading.  
**Core idea:** Modules split code into files with explicit exports and imports. Each module has its own scope and is evaluated once per module identity.

## Mark a browser script as a module

~~~html
<script type="module" src="./main.js"></script>
~~~

Then `main.js` can import values from another module:

~~~js
import { formatTitle } from "./format.js";
console.log(formatTitle("Modules"));
~~~

Serve module files through a local web server. Opening an HTML file directly with a `file:` URL can prevent module loading because of browser security rules.

## Module behavior

- Each module has its own top-level scope.
- Modules run in strict mode.
- Browser module scripts are deferred by default.
- Imports and exports are static declarations and belong at the top level.
- Imported bindings are read-only live bindings to the exported value.
- Relative browser module specifiers commonly include the file extension.

## Split responsibilities

~~~text
src/
    main.js
    math.js
    messages.js
~~~

Keep related behavior together. A small project does not need a separate file for every one-line helper.

## Solved review

1. **How does an HTML page load a module?** With `<script type="module">`.
2. **Do modules share ordinary top-level variables automatically?** No. Each module has its own scope.
3. **Can an import statement be placed inside an `if` block?** Static imports must be at module top level; use `import()` for conditional loading.

## Solved exercise

Load `main.js` as a module in HTML:

~~~html
<script type="module" src="./main.js"></script>
~~~

This enables module syntax in that file.

## Solved coding challenge

Create a reusable text formatter in one module and consume it from another:

~~~js
// text.js
export function addPeriod(text) {
    return text.endsWith(".") ? text : `${text}.`;
}
~~~

~~~js
// main.js
import { addPeriod } from "./text.js";
console.log(addPeriod("Modules are reusable"));
~~~

The result is `Modules are reusable.`

| [Previous: Use the Promise Reference](235-use-the-promise-reference.md) | [Next: Export Values from a Module](237-export-values-from-a-module.md) |
| --- | ---: |
## References

- [JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
