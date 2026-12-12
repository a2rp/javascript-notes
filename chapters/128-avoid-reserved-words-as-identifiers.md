# Chapter 128 - Avoid Reserved Words as Identifiers

| Previous | Next |
| --- | --- |
| [Navigate the JavaScript Statements Reference](127-navigate-the-javascript-statements-reference.md) | [Choose JavaScript Operators](129-choose-javascript-operators.md) |

JavaScript reserves some words for the language grammar. A reserved word cannot be used as an ordinary variable or function name in the same context.

## Use clear names that are not keywords

~~~js
// Invalid declaration:
// const class = "Beginner";

const className = "Beginner";
console.log(className);
~~~

Common reserved words include `const`, `let`, `function`, `return`, `if`, `else`, `for`, `while`, `class`, `new`, `this`, `try`, `catch`, and `throw`.

## Context matters

Some words have special meaning only in particular contexts. For example, `await` is used inside async functions and modules, while `yield` is used in generator functions. Avoid using these as ordinary names even in contexts where a particular runtime might permit them.

~~~js
async function loadMessage() {
    const response = await Promise.resolve("ready");
    return response;
}
~~~

## Property names can differ from variable names

Many reserved words can be used as property names because the object syntax makes their role clear.

~~~js
const options = {
    default: "compact",
    class: "menu-item",
};

console.log(options.default);
console.log(options.class);
~~~

The same word can therefore be invalid as a binding but valid after a dot or as a quoted object key. Prefer names that communicate their purpose clearly.

## Do not rely on old lists alone

The exact set includes standard keywords, strict-mode restrictions, and context-sensitive words. If a name produces a syntax error, check the language grammar for the JavaScript version your project targets. A linter can catch many naming and syntax issues early.

## Exercises with answers

1. **Why is `const return = 4` invalid?**

   `return` is reserved for returning from functions.

2. **Can `default` be a property name?**

   Yes. For example, `options.default` is valid.

3. **What could you name a variable that stores a class label?**

   `className` or `cssClass`.

### Coding challenge with solution

Rewrite the invalid declarations with meaningful names and use the object fields.

~~~js
const className = "notice";
const defaultMessage = "Saved";
const settings = {
    default: defaultMessage,
    class: className,
};

console.log(`${settings.class}: ${settings.default}`); // notice: Saved
~~~

| Previous | Next |
| --- | --- |
| [Navigate the JavaScript Statements Reference](127-navigate-the-javascript-statements-reference.md) | [Choose JavaScript Operators](129-choose-javascript-operators.md) |
## References

- [Lexical grammar: keywords](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#keywords)
