# Chapter 136 - Trace JavaScript Project History

| Previous | Next |
| --- | --- |
| [Build a Form with Friendly Validation](135-build-a-form-with-friendly-validation.md) | [Connect JavaScript to the Browser Document](137-connect-javascript-to-the-browser-document.md) |

JavaScript began as a browser scripting language and grew into a standardized language used across browsers, servers, and tools. Its standard is named ECMAScript, and the language continues to evolve through a shared standards process.

## A short timeline

| Year | Milestone |
| --- | --- |
| 1995 | Brendan Eich created JavaScript for the Netscape browser. |
| 1997 | ECMAScript became an international standard through ECMA-262. |
| 1999 | ECMAScript 3 added features that shaped years of browser scripting. |
| 2009 | ECMAScript 5 added important improvements and strict mode. |
| 2015 | ECMAScript 2015, commonly called ES6, introduced major additions such as `let`, `const`, classes, modules, and arrow functions. |
| 2016 onward | New ECMAScript editions have been published regularly. |

## JavaScript and ECMAScript

JavaScript is the name developers usually use for the language. ECMAScript is the specification that defines its core syntax and behavior. Browsers add web APIs, such as the DOM, on top of the language.

~~~js
const greeting = "Hello"; // JavaScript language feature
document.querySelector("h1").textContent = greeting; // browser DOM API
~~~

Knowing the difference helps explain why a JavaScript feature may work in one runtime but a browser API does not exist in another runtime.

## Why versions matter

Newer syntax can make code clearer, but a project should consider its target browsers and runtime. Build tools can transform some syntax for older environments, while some APIs require separate support or a fallback.

~~~js
const doubled = [2, 4, 6].map((value) => value * 2);
~~~

The arrow function and `const` syntax arrived with ES2015. Modern browser and server environments support them, but old environments may need transpilation.

## Exercises with answers

1. **What is ECMAScript?**

   It is the standard that defines the core JavaScript language.

2. **Is `document.querySelector()` part of the core ECMAScript language?**

   No. It is a browser DOM API.

3. **Why should a project consider its target environment before using a new feature?**

   The runtime may not support the syntax or API unless it is transformed or supplied another way.

### Coding challenge with solution

Represent the timeline as data and print it in chronological order.

~~~js
const milestones = [
    { year: 2015, event: "ES2015 introduces a major language update" },
    { year: 1997, event: "ECMAScript becomes a standard" },
    { year: 1995, event: "JavaScript is created" },
];

for (const milestone of [...milestones].sort((a, b) => a.year - b.year)) {
    console.log(`${milestone.year}: ${milestone.event}`);
}
~~~

The spread copy keeps the original `milestones` array in its original order while `sort()` changes the copied array.

| Previous | Next |
| --- | --- |
| [Build a Form with Friendly Validation](135-build-a-form-with-friendly-validation.md) | [Connect JavaScript to the Browser Document](137-connect-javascript-to-the-browser-document.md) |
## References

- [JavaScript history](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Introduction#javascript_history)
