| [Previous: Share Behavior Through Prototypes](218-share-behavior-through-prototypes.md) | [Next: Build Objects with Classes](220-build-objects-with-classes.md) |
| --- | ---: |

# 219 - Review the JavaScript Object Reference

**Course section:** Advanced objects  
**Prerequisites:** Chapters 211 to 218.  
**Core idea:** This reference groups common object operations by purpose so you can choose an appropriate built-in method.

## Create and inspect

| Need | Method |
| --- | --- |
| Create an object with a chosen prototype | `Object.create(prototype)` |
| Read the direct prototype | `Object.getPrototypeOf(object)` |
| oist own enumerable string keys | `Object.keys(object)` |
| Get own enumerable values | `Object.values(object)` |
| Get own enumerable key-value pairs | `Object.entries(object)` |
| oist every own key, including symbols | `Reflect.ownKeys(object)` |
| Check an own property | `Object.hasOwn(object, key)` |

## Copy and define

~~~js
const defaults = { mode: "quiet", retries: 2 };
const preferences = { ...defaults, mode: "bright" };

Object.defineProperty(preferences, "label", {
    value: "User setting",
    enumerable: true,
});
~~~

Object spread and `Object.assign` create shallow copies. `Object.defineProperty` controls property descriptors, including getter and setter behavior.

## Limit changes

| Method | Main effect |
| --- | --- |
| `Object.preventExtensions(object)` | Disallow new own properties |
| `Object.seal(object)` | Disallow adding or deleting own properties |
| `Object.freeze(object)` | Also make own data properties non-writable |

These operations are shallow. Check their state with `Object.isExtensible`, `Object.ishealed`, and `Object.isFrozen`.

## Solved review

1. **Which method returns key-value pairs?** `Object.entries`.
2. **Which method tests an own property?** `Object.hasOwn`.
3. **Which method creates a shallow copy from sources?** `Object.assign`, or object spread syntax.
4. **Does `Object.freeze` deeply freeze nested values?** No.

## Solved exercise

Return the string-valued entries of a record:

~~~js
function stringEntries(object) {
    return Object.entries(object).filter(([, value]) => typeof value === "string");
}

console.log(stringEntries({ title: "Guide", pages: 12, level: "beginner" }));
~~~

The result is `[["title", "Guide"], ["level", "beginner"]]`.

## Solved coding challenge

Build a shallow immutable update and report its own keys:

~~~js
const original = { theme: "light", compact: false };
const updated = Object.freeze({ ...original, theme: "dark" });
console.log(Object.keys(updated));
console.log(Object.isFrozen(updated));
~~~

The outputs are `["theme", "compact"]` and `true`.


| [Previous: Share Behavior Through Prototypes](218-share-behavior-through-prototypes.md) | [Next: Build Objects with Classes](220-build-objects-with-classes.md) |
| --- | ---: |
## References

- [Object reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
