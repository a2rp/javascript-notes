| [Previous: Explore JavaScript Metaprogramming](241-explore-javascript-metaprogramming.md) | [Next: Intercept Object Operations with Proxy](243-intercept-object-operations-with-proxy.md) |
| --- | ---: |

# 242 - Inspect Objects with Reflect

**Course section:** Modules and metaprogramming  
**Prerequisites:** Chapter 241 and basic objects.  
**Core idea:** `Reflect` exposes methods for performing standard object operations through function calls.

## Read and write properties

~~~js
const task = { title: "Review notes" };

console.log(Reflect.get(task, "title"));
Reflect.set(task, "done", true);
console.log(task.done);
~~~

`Reflect.get` and `Reflect.set` correspond to property access and assignment. `Reflect.set` returns a boolean indicating whether the write succeeded.

## Check and define properties

~~~js
const user = { name: "Ari" };

console.log(Reflect.has(user, "name"));
Reflect.defineProperty(user, "role", {
    value: "developer",
    enumerable: true,
});
console.log(Reflect.ownKeys(user));
~~~

Other useful methods include `Reflect.deleteProperty`, `Reflect.getOwnPropertyDescriptor`, `Reflect.getPrototypeOf`, and `Reflect.setPrototypeOf`.

## Call and construct functions

~~~js
function greet(greeting, name) {
    return `${greeting}, ${name}`;
}

console.log(Reflect.apply(greet, undefined, ["Hello", "Sam"]));

class Point {
    constructor(x, y) {
        this.x = x;
        this.y = y;
    }
}

console.log(Reflect.construct(Point, [4, 7]));
~~~

Use direct syntax when it is clearer. `Reflect` is especially useful inside proxy traps, where it forwards the operation that the trap intercepted.

## Solved review

1. **What does `Reflect.get(object, key)` do?** Reads the object's property at `key`.
2. **What does `Reflect.set` return?** A boolean that reports whether the assignment succeeded.
3. **Why is `Reflect` often paired with `Proxy`?** A trap can inspect an operation and then delegate the default behavior to `Reflect`.

## Solved exercise

Add an `active` property with `Reflect.set` and check it:

~~~js
const session = {};
const changed = Reflect.set(session, "active", true);
console.log(changed, Reflect.get(session, "active"));
~~~

The output is `true true`.

## Solved coding challenge

Write a helper that safely reads a property and provides a fallback:

~~~js
function readOr(object, key, fallback) {
    return Reflect.has(object, key) ? Reflect.get(object, key) : fallback;
}

console.log(readOr({ count: 3 }, "count", 0));
console.log(readOr({}, "count", 0));
~~~

The outputs are `3` and `0`.

| [Previous: Explore JavaScript Metaprogramming](241-explore-javascript-metaprogramming.md) | [Next: Intercept Object Operations with Proxy](243-intercept-object-operations-with-proxy.md) |
| --- | ---: |
## References

- [Reflect](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect)
