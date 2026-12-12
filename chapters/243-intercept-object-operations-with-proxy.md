| [Previous: Inspect Objects with Reflect](242-inspect-objects-with-reflect.md) | [Next: Review the Metaprogramming Reference](244-review-the-metaprogramming-reference.md) |
| --- | ---: |

# 243 - Intercept Object Operations with Proxy

**Course section:** Modules and metaprogramming  
**Prerequisites:** Chapters 241 and 242.  
**Core idea:** A `Proxy` wraps a target and lets a handler intercept selected operations through traps.

## Create a proxy

~~~js
const target = { score: 8 };
const proxy = new Proxy(target, {
    get(object, property, receiver) {
        console.log(`Reading ${String(property)}`);
        return Reflect.get(object, property, receiver);
    },
});

console.log(proxy.score);
~~~

The target stores the data. The handler defines optional traps. The receiver is the proxy or object through which the operation happened.

## Validate assignments

~~~js
const product = new Proxy({ price: 10 }, {
    set(targetObject, property, value, receiver) {
        if (property === "price" && (!Number.isFinite(value) || value < 0)) {
            throw new RangeError("Price must be a non-negative number");
        }
        return Reflect.set(targetObject, property, value, receiver);
    },
});

product.price = 15;
~~~

Common traps include `get`, `set`, `has`, `deleteProperty`, `ownKeys`, `apply`, and `construct`.

## Keep proxy behavior valid

Proxy traps have rules. For example, a trap cannot claim that a non-configurable property is missing when the target still owns it. Forwarding with `Reflect` is a good default when the trap only adds logging or validation.

~~~js
const labels = new Proxy({ ready: true }, {
    has(targetObject, property) {
        console.log(`Checking ${String(property)}`);
        return Reflect.has(targetObject, property);
    },
});

console.log("ready" in labels);
~~~

## Solved review

1. **What is the target?** The object or function wrapped by a proxy.
2. **What is a trap?** A handler method that intercepts one kind of operation.
3. **Why should traps return expected values?** JavaScript relies on their contracts and may reject results that violate target invariants.

## Solved exercise

Intercept the `in` operator and forward the check:

~~~js
const config = new Proxy({ mode: "safe" }, {
    has(targetObject, property) {
        console.log(`Checking ${String(property)}`);
        return Reflect.has(targetObject, property);
    },
});

console.log("mode" in config);
~~~

The trap logs the property and returns `true`.

## Solved coding challenge

Build a numeric counter that only accepts integer updates:

~~~js
const counter = new Proxy({ value: 0 }, {
    set(targetObject, property, value, receiver) {
        if (property === "value" && !Number.isInteger(value)) {
            throw new TypeError("Counter value must be an integer");
        }
        return Reflect.set(targetObject, property, value, receiver);
    },
});

counter.value = counter.value + 1;
console.log(counter.value);
~~~

The counter becomes `1`; a decimal assignment throws a `TypeError`.

| [Previous: Inspect Objects with Reflect](242-inspect-objects-with-reflect.md) | [Next: Review the Metaprogramming Reference](244-review-the-metaprogramming-reference.md) |
| --- | ---: |
## References

- [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
