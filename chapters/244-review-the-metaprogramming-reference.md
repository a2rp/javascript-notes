| [Previous: Intercept Object Operations with Proxy](243-intercept-object-operations-with-proxy.md) | [Next: Store Numeric Data in Typed Arrays](245-store-numeric-data-in-typed-arrays.md) |
| --- | ---: |

# 244 - Review the Metaprogramming Reference

**Course section:** Modules and metaprogramming  
**Prerequisites:** Chapters 241 to 243.  
**Core idea:** Choose the narrowest `Reflect` method or proxy trap that matches the object operation you need to perform or intercept.

## Reflect method map

| Goal | Method | Example |
| --- | --- | --- |
| Read a property | `Reflect.get` | `Reflect.get(user, "name")` |
| Write a property | `Reflect.set` | `Reflect.set(user, "active", true)` |
| Test property presence | `Reflect.has` | `Reflect.has(user, "name")` |
| Delete a property | `Reflect.deleteProperty` | `Reflect.deleteProperty(user, "draft")` |
| List own keys | `Reflect.ownKeys` | `Reflect.ownKeys(user)` |
| Call a function | `Reflect.apply` | `Reflect.apply(fn, thisValue, args)` |
| Construct an instance | `Reflect.construct` | `Reflect.construct(Point, [2, 3])` |

## Common proxy traps

~~~js
const data = new Proxy({ count: 2 }, {
    get(target, key, receiver) {
        return Reflect.get(target, key, receiver);
    },
    set(target, key, value, receiver) {
        return Reflect.set(target, key, value, receiver);
    },
    has(target, key) {
        return Reflect.has(target, key);
    },
});
~~~

Add custom behavior only where required. A transparent trap simply forwards the operation.

## Choose a simple design

- Use `Reflect` for programmatic access to normal object operations.
- Use `Proxy` when code must observe or customize an operation.
- Use a regular function or class when explicit methods communicate intent better.
- Test edge cases around missing properties, descriptors, and non-configurable properties.

## Solved review

1. **Which method checks if a property exists, including inherited properties?** `Reflect.has`.
2. **Which trap intercepts property assignment?** `set`.
3. **Should every object be wrapped in a proxy?** No. Use proxies only when interception is useful.

## Solved exercise

Delete a temporary property and confirm the result:

~~~js
const draft = { title: "Idea", temporary: true };
const removed = Reflect.deleteProperty(draft, "temporary");
console.log(removed, Reflect.has(draft, "temporary"));
~~~

The output is `true false`.

## Solved coding challenge

Create a reusable proxy that logs writes while retaining normal assignment behavior:

~~~js
function withWriteLog(target) {
    return new Proxy(target, {
        set(object, key, value, receiver) {
            console.log(`Set ${String(key)} to ${value}`);
            return Reflect.set(object, key, value, receiver);
        },
    });
}

const preferences = withWriteLog({ theme: "light" });
preferences.theme = "dark";
~~~

The handler logs the change and the target receives the new theme.

| [Previous: Intercept Object Operations with Proxy](243-intercept-object-operations-with-proxy.md) | [Next: Store Numeric Data in Typed Arrays](245-store-numeric-data-in-typed-arrays.md) |
| --- | ---: |
## References

- [Meta programming reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Meta_programming)
