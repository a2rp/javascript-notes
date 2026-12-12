| [Previous: Organize Code with JavaScript Modules](236-organize-code-with-javascript-modules.md) | [Next: Import Values from a Module](238-import-values-from-a-module.md) |
| --- | ---: |

# 237 - Export Values from a Module

**Course section:** Modules and metaprogramming  
**Prerequisites:** Chapter 236.  
**Core idea:** Export declarations define which values another module may import. A module can expose named exports and one default export.

## Named exports

~~~js
export const taxRate = 0.08;

export function addTax(price) {
    return price * (1 + taxRate);
}
~~~

You can also declare first and export a group later:

~~~js
const minimum = 0;
function clamp(value) {
    return Math.max(minimum, value);
}

export { minimum, clamp };
~~~

## Rename an export

~~~js
const internalLabel = "Ready";
export { internalLabel as statusLabel };
~~~

The public export name is `statusLabel`; the internal variable remains `internalLabel`.

## Default export

A module can have one default export:

~~~js
export default function createMessage(text) {
    return `Notice: ${text}`;
}
~~~

Or export an existing value with `export default value`. Named and default exports can coexist. Choose a default export when the module's main value has one obvious role.

## Re-export values

~~~js
export { addTax } from "./prices.js";
export { default as createMessage } from "./messages.js";
~~~

Re-exports can provide a smaller public entry point for a group of modules.

## Solved review

1. **Can a module have several named exports?** Yes.
2. **How many default exports can one module have?** One.
3. **Can an export have a different public name?** Yes, use `as` in an export list.

## Solved exercise

Export a constant and function by name:

~~~js
export const greeting = "Hello";
export function greet(name) {
    return `${greeting}, ${name}`;
}
~~~

The module exposes both `greeting` and `greet` as named exports.

## Solved coding challenge

Create one module that exports named conversion helpers and a default description:

~~~js
export const toMinutes = (hours) => hours * 60;
export const toSeconds = (minutes) => minutes * 60;
export default "Time conversion tools";
~~~

Another module can import the named helpers and default string using the appropriate import syntax.

| [Previous: Organize Code with JavaScript Modules](236-organize-code-with-javascript-modules.md) | [Next: Import Values from a Module](238-import-values-from-a-module.md) |
| --- | ---: |
## References

- [export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)
