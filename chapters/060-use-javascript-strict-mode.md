# Chapter 060 - Use JavaScript Strict Mode

| Previous | Next |
| --- | --- |
| [Choose Between var, let, and const](059-choose-between-var-let-and-const.md) | [Work with JavaScript Dates](061-work-with-javascript-dates.md) |

Strict mode enables stricter parsing and runtime behavior for JavaScript. It helps surface some mistakes that older, non-strict scripts could silently accept.

## Enable strict mode in a script

Place the directive at the very beginning of a script or function body:

~~~js
"use strict";

const message = "Strict mode is active";
console.log(message);
~~~

The directive must be a plain string expression at the beginning of the scope. A comment may appear before it, but ordinary statements before it prevent it from being a directive for that scope.

## Accidental global assignment becomes an error

Without strict mode, assigning to an undeclared name could create a global variable in older scripts. Strict mode throws an error instead:

~~~js
"use strict";

// count = 3; // ReferenceError: count was not declared
const count = 3;
console.log(count);
~~~

Declare variables with const or let before assigning them.

## A plain function call has no global this

In strict mode, this inside a plain function call is undefined:

~~~js
"use strict";

function inspectThis() {
    return this;
}

console.log(inspectThis()); // undefined
~~~

This can expose a detached method call that incorrectly expects an object:

~~~js
"use strict";

const item = {
    name: "Notebook",
    readName() {
        return this.name;
    },
};

console.log(item.readName()); // Notebook
~~~

## Modules and classes are strict by default

JavaScript modules and class bodies already use strict mode automatically. Adding the directive inside a module is usually unnecessary, but understanding the behavior helps when reading older script files.

## Strict mode does not fix every bug

Strict mode catches certain mistakes. It does not validate program logic, check user input, or make code secure by itself. Use clear declarations, thoughtful validation, and tests for those needs.

## Common mistakes

- Putting the directive after executable statements means it will not enable strict mode for that scope.
- Strict mode does not create a new scope.
- Not every unusual behavior is prohibited. The directive only changes specific JavaScript rules.
- Modules and class code are strict automatically.

## Exercises with solutions

### Exercise 1

Where should the strict directive go? At the beginning of the script or function body.

~~~js
"use strict";
const status = "ready";
console.log(status);
~~~

### Exercise 2

What happens with the undeclared assignment? It throws a ReferenceError.

~~~js
"use strict";
// result = 9;
const result = 9;
console.log(result);
~~~

### Exercise 3

What does this return in a plain strict function call? undefined.

~~~js
"use strict";
function currentContext() {
    return this;
}
console.log(currentContext()); // undefined
~~~

## Coding challenge - Find unsafe assignments

Repair the function by declaring the local variable. This avoids an accidental global:

~~~js
"use strict";

function calculateTotal(price, quantity) {
    const total = price * quantity;
    return total;
}

console.log(calculateTotal(8, 3)); // 24
~~~

## Key takeaways

- Strict mode rejects some unsafe or confusing legacy behaviors.
- Put the directive at the start of a script or function body.
- Declare variables before assignment to avoid accidental globals.
- Modules and classes are strict by default.

| Previous | Next |
| --- | --- |
| [Choose Between var, let, and const](059-choose-between-var-let-and-const.md) | [Work with JavaScript Dates](061-work-with-javascript-dates.md) |
## References

- [Strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)
