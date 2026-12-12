| [Previous: Manage Resources with JavaScript](278-manage-resources-with-javascript.md) | [Next: Run JavaScript with Node.js](280-run-javascript-with-nodejs.md) |
| --- | ---: |

# 279 - Explore Advanced JavaScript Modules

**Course section:** Modern JavaScript and runtime tools  
**Prerequisites:** Chapters 236 to 240 and asynchronous JavaScript.  
**Core idea:** Modules can expose named or default values, load dependencies asynchronously, and access metadata about their own module context.

## Named and default exports

~~~js
// math.js
export const add = (left, right) => left + right;
export default function multiply(left, right) {
    return left * right;
}
~~~

~~~js
// main.js
import multiply, { add as sum } from "./math.js";
console.log(sum(2, 3), multiply(2, 3));
~~~

A module can have one default export and any number of named exports. Named imports use the exported name unless renamed with `as`.

## Re-export selected values

~~~js
// geometry/index.js
export { areaOfCircle } from "./circle.js";
export { areaOfRectangle } from "./rectangle.js";
~~~

Re-export files can provide a convenient public entry point. Keep the module graph understandable and avoid unnecessary layers or circular dependencies.

## Read module metadata

~~~js
const dataUrl = new URL("./data.json", import.meta.url);
console.log(dataUrl.href);
~~~

`import.meta` is available in modules and contains host-provided metadata. In browsers, `import.meta.url` is useful for creating URLs relative to the current module.

## Top-level await and JSON modules

In environments that support it, a module can use `await` at the top level:

~~~js
const response = await fetch("./config.json");
if (!response.ok) throw new Error("Configuration could not be loaded");
export const config = await response.json();
~~~

Top-level `await` makes dependent modules wait for this module's asynchronous evaluation. Use it only when module initialization truly depends on the result. JSON module import syntax and support vary by host and tooling, so confirm the target environment before using import attributes.

## Solved review

1. **How many default exports can one module have?** One.
2. **What does `import.meta.url` identify in a browser module?** The URL of that module.
3. **What effect can top-level `await` have on dependent modules?** They wait for the asynchronous module evaluation to finish.

## Solved exercise

Import a default function and a named constant:

~~~js
import createLabel, { prefix } from "./labels.js";
console.log(createLabel(prefix, "Intl"));
~~~

The default binding and named binding are imported using different syntax.

## Solved coding challenge

Create a public entry module that re-exports two helpers, then import them:

~~~js
// helpers/index.js
export { formatCount } from "./format-count.js";
export { formatDate } from "./format-date.js";
~~~

~~~js
// app.js
import { formatCount, formatDate } from "./helpers/index.js";
console.log(formatCount(1200), formatDate(new Date()));
~~~

The consumer imports the selected public functions from one clear module path.

| [Previous: Manage Resources with JavaScript](278-manage-resources-with-javascript.md) | [Next: Run JavaScript with Node.js](280-run-javascript-with-nodejs.md) |
| --- | ---: |
## References

- [JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
