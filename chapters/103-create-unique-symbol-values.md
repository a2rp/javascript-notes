# Chapter 103 - Create Unique Symbol Values

| Previous | Next |
| --- | --- |
| [Work with JavaScript Objects](102-work-with-javascript-objects.md) | [Check Values with the typeof Operator](104-check-values-with-the-typeof-operator.md) |

A Symbol is a primitive value that is unique each time it is created. Symbols are useful as keys when a property name should not collide with another key.

## Create symbols

~~~js
const firstId = Symbol("id");
const secondId = Symbol("id");

console.log(firstId === secondId); // false
~~~

The optional description helps debugging. It does not determine identity.

## Use a symbol as an object key

~~~js
const internalId = Symbol("internal id");
const record = {
    name: "Rin",
    [internalId]: 42,
};

console.log(record[internalId]); // 42
~~~

The key must use brackets in an object literal. Regular enumeration such as `Object.keys()` skips symbol-keyed properties. Use `Object.getOwnPropertySymbols()` or `Reflect.ownKeys()` to find them.

~~~js
console.log(Reflect.ownKeys(record));
~~~

## Shared symbols with Symbol.for

`Symbol.for()` looks up a symbol in a shared registry by string key. Calling it again with the same key returns the same symbol.

~~~js
const one = Symbol.for("app.status");
const two = Symbol.for("app.status");
console.log(one === two); // true
console.log(Symbol.keyFor(one)); // "app.status"
~~~

Do not use `Symbol.for()` when you need a fresh unique symbol.

## Exercises

1. Create two symbols with the description `"token"` and compare them.
2. Add a symbol-keyed property to an object and read it back.
3. How is `Symbol.for("mode")` different from `Symbol("mode")`?

### Coding challenge

Give a task record a symbol-keyed private-style tracking code and list all own keys.

~~~js
const trackingCode = Symbol("tracking code");
const task = { title: "Review draft", [trackingCode]: "T-204" };

console.log(task.title);
console.log(task[trackingCode]);
console.log(Reflect.ownKeys(task));
~~~

Symbol keys are not truly private. They mainly reduce accidental naming collisions.

| Previous | Next |
| --- | --- |
| [Work with JavaScript Objects](102-work-with-javascript-objects.md) | [Check Values with the typeof Operator](104-check-values-with-the-typeof-operator.md) |
## References

- [Symbol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol)
