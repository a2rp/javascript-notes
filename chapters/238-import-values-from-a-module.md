| [Previous: Export Values from a Module](237-export-values-from-a-module.md) | [Next: Group Imports in a Namespace](239-group-imports-in-a-namespace.md) |
| --- | ---: |

# 238 - Import Values from a Module

**Course section:** Modules and metaprogramming  
**Prerequisites:** Chapters 236 to 237.  
**Core idea:** Import declarations connect a module to exports from another module. The import names and specifier must match the module's public interface.

## Import named exports

~~~js
import { addTax, taxRate } from "./prices.js";

console.log(addTax(50));
console.log(taxRate);
~~~

Use braces for named exports. Rename an imported binding with `as`:

~~~js
import { addTax as calculateTotal } from "./prices.js";
~~~

## Import a default export

~~~js
import createMessage from "./messages.js";
console.log(createMessage("Saved"));
~~~

The local name can be chosen by the importing module. Import default and named exports together:

~~~js
import createMessage, { addTax } from "./tools.js";
~~~

## Import for side effects

~~~js
import "./register-custom-elements.js";
~~~

This evaluates the module without importing a binding. Use this when the module intentionally performs setup.

## Specifiers and cycles

Relative imports use paths such as `./helper.js` and `../shared/data.js`. Browser module imports should use browser-resolvable URLs. Avoid circular dependencies where modules depend on each other's initialization order.

## Solved review

1. **How do named imports appear?** Inside braces.
2. **Can a default import choose its local name?** Yes.
3. **Can an import declaration be conditional?** No, use dynamic `import()` for conditional loading.

## Solved exercise

Import and rename a named export:

~~~js
import { toMinutes as minutesFromHours } from "./time.js";
console.log(minutesFromHours(2));
~~~

Assuming `toMinutes(hours)` is exported, the result is `120`.

## Solved coding challenge

Import both kinds of exports and build a sentence:

~~~js
import title, { toMinutes } from "./time-tools.js";
console.log(`${title}: ${toMinutes(3)} minutes`);
~~~

If the module exports `"Time tools"` as default and `toMinutes(3)` returns `180`, the result is `Time tools: 180 minutes`.

| [Previous: Export Values from a Module](237-export-values-from-a-module.md) | [Next: Group Imports in a Namespace](239-group-imports-in-a-namespace.md) |
| --- | ---: |
## References

- [import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
