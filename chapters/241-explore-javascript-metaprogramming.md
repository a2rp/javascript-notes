| [Previous: Load Modules When Needed](240-load-modules-when-needed.md) | [Next: Inspect Objects with Reflect](242-inspect-objects-with-reflect.md) |
| --- | ---: |

# 241 - Explore JavaScript Metaprogramming

**Course section:** Modules and metaprogramming  
**Prerequisites:** Chapters 102 to 104 and 170 to 172.  
**Core idea:** Metaprogramming means writing code that observes or customizes how other code interacts with objects and functions.

## Ordinary object behavior

JavaScript already lets code inspect and change objects:

~~~js
const profile = { name: "Mira" };
console.log(Object.keys(profile));
profile.name = "Mira Rao";
~~~

Metaprogramming builds on this object model. The `Reflect` API provides methods for common object operations. A `Proxy` can intercept selected operations such as reading a property or assigning a value.

## Use a proxy to observe reads

~~~js
const settings = { theme: "dark" };
const observedSettings = new Proxy(settings, {
    get(target, property, receiver) {
        console.log(`Read: ${String(property)}`);
        return Reflect.get(target, property, receiver);
    },
});

console.log(observedSettings.theme);
~~~

The proxy logs the property access, then forwards it to the original object.

## Use a proxy to validate writes

~~~js
const account = new Proxy({ balance: 0 }, {
    set(target, property, value, receiver) {
        if (property === "balance" && value < 0) {
            throw new RangeError("Balance cannot be negative");
        }
        return Reflect.set(target, property, value, receiver);
    },
});

account.balance = 25;
~~~

Keep handlers predictable. A proxy should preserve the normal object contract unless changing it is the feature you intend to provide.

## When this is useful

- Validate values at an object boundary.
- Log or measure object access while debugging.
- Create controlled views over data.
- Build framework features that react to property access.

Prefer ordinary functions and classes when they solve the problem more clearly. Proxies can make behavior harder to trace.

## Solved review

1. **What is metaprogramming?** Code that observes or customizes the behavior of other code, often through objects.
2. **What does a proxy handler contain?** Trap functions for operations such as property reads and writes.
3. **Why forward with `Reflect`?** It performs the corresponding standard operation while preserving expected behavior.

## Solved exercise

Create an object that logs reads of its `title` property:

~~~js
const book = new Proxy({ title: "Small Steps" }, {
    get(target, property, receiver) {
        console.log(`Reading ${String(property)}`);
        return Reflect.get(target, property, receiver);
    },
});

console.log(book.title);
~~~

Reading `title` is logged, and the original value is returned.

## Solved coding challenge

Create a proxy that rejects blank names:

~~~js
const person = new Proxy({ name: "Asha" }, {
    set(target, property, value, receiver) {
        if (property === "name" && value.trim() === "") {
            throw new Error("Name is required");
        }
        return Reflect.set(target, property, value, receiver);
    },
});

person.name = "Ira";
console.log(person.name);
~~~

The proxy accepts a nonblank name and continues to behave like an ordinary object for other assignments.

| [Previous: Load Modules When Needed](240-load-modules-when-needed.md) | [Next: Inspect Objects with Reflect](242-inspect-objects-with-reflect.md) |
| --- | ---: |
## References

- [Meta programming](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Meta_programming)
