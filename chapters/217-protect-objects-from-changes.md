| [Previous: Copy and Update Objects Safely](216-copy-and-update-objects-safely.md) | [Next: Share Behavior Through Prototypes](218-share-behavior-through-prototypes.md) |
| --- | ---: |

# 217 - Protect Objects from Changes

**Course section:** Advanced objects  
**Prerequisites:** Chapters 049 to 055 and 213 to 216.  
**Core idea:** `preventExtensions`, `seal`, and `freeze` restrict different kinds of object changes. These protections are shallow unless nested objects are protected separately.

## Prevent adding properties

~~~js
const settings = { mode: "quiet" };
Object.preventExtensions(settings);
~~~

The object cannot receive new own properties, but existing writable properties can still change and properties can be deleted.

## Seal an object

~~~js
const user = { name: "Avi" };
Object.seal(user);
user.name = "Avi R";
~~~

Sealing prevents adding or deleting own properties. Existing writable data properties can still be changed.

## Freeze an object

~~~js
const point = Object.freeze({ x: 2, y: 5 });
~~~

Freezing prevents extensions and makes own data properties non-writable and non-configurable. In strict mode, a disallowed assignment can throw a `TypeError`; otherwise it may fail silently.

## Protection is shallow

~~~js
const config = Object.freeze({ display: { theme: "light" } });
config.display.theme = "dark";
~~~

The outer object's `display` reference cannot be replaced, but the nested object remains mutable. `Object.isFrozen`, `Object.isSealed`, and `Object.isExtensible` inspect the outer object.

## Solved review

1. **Which method prevents new properties only?** `Object.preventExtensions`.
2. **Can a sealed object's existing writable value change?** Yes.
3. **Does freeze recursively freeze nested objects?** No.

## Solved exercise

Freeze a configuration and inspect its state:

~~~js
const config = Object.freeze({ retries: 2 });
console.log(Object.isFrozen(config));
~~~

The result is `true`.

## Solved coding challenge

Write a helper that prevents new properties and reports whether it succeeded:

~~~js
function lockShape(object) {
    Object.preventExtensions(object);
    return !Object.isExtensible(object);
}

console.log(lockShape({ ready: true }));
~~~

The result is `true`.


| [Previous: Copy and Update Objects Safely](216-copy-and-update-objects-safely.md) | [Next: Share Behavior Through Prototypes](218-share-behavior-through-prototypes.md) |
| --- | ---: |
## References

- [Object.freeze()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze)
