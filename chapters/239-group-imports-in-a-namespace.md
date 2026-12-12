| [Previous: Import Values from a Module](238-import-values-from-a-module.md) | [Next: Load Modules When Needed](240-load-modules-when-needed.md) |
| --- | ---: |

# 239 - Group Imports in a Namespace

**Course section:** Modules and metaprogramming  
**Prerequisites:** Chapters 236 to 238.  
**Core idea:** A namespace import collects a module's named exports under one local object-like binding.

## Import named exports as a namespace

~~~js
import * as dateTools from "./date-tools.js";

console.log(dateTools.formatDate(new Date()));
console.log(dateTools.daysInWeek);
~~~

Each exported name is accessed through `dateTools`. The namespace import is useful when a module has several related functions and a qualified name improves readability.

## Namespace versus default import

~~~js
import mainTool, * as allTools from "./tools.js";
~~~

`mainTool` is the default export. `allTools` contains the module's named exports. The module namespace is not a writable place for adding exports at runtime.

## Avoid global namespace patterns

Modules already provide file scope. Prefer explicit imports over attaching helpers to `window`:

~~~js
// Prefer this in a module
import { formatPrice } from "./price-tools.js";
~~~

Global variables can collide and make dependencies hard to find.

## Solved review

1. **What does `import * as tools` collect?** The module's named exports in a namespace object.
2. **Does it include the default export as a named property?** The default export is available as `tools.default`.
3. **Can you assign a new property to a module namespace object?** No, module namespaces are not ordinary mutable objects.

## Solved exercise

Use a namespace import to call a named function:

~~~js
import * as text from "./text-tools.js";
console.log(text.capitalize("module"));
~~~

The function is reached through the local namespace `text`.

## Solved coding challenge

Import a group of geometry operations and calculate a rectangle's perimeter:

~~~js
import * as geometry from "./geometry.js";
const perimeter = geometry.add(geometry.multiply(2, 8), geometry.multiply(2, 3));
console.log(perimeter);
~~~

If the module exports `add` and `multiply`, the result is `22`.

| [Previous: Import Values from a Module](238-import-values-from-a-module.md) | [Next: Load Modules When Needed](240-load-modules-when-needed.md) |
| --- | ---: |
## References

- [import * as syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import#importing_defaults)
