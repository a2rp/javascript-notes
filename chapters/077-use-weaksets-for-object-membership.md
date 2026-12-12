# Chapter 077 - Use WeakSets for Object Membership

| Previous | Next |
| --- | --- |
| [Combine and Compare Sets](076-combine-and-compare-sets.md) | [Review JavaScript Set Tools](078-review-javascript-set-tools.md) |

A WeakSet stores object references without keeping those objects alive solely because they are in the collection. It is useful for tracking whether an object has been seen or marked.

## Add objects and check membership

~~~js
const processed = new WeakSet();
const message = { id: 1 };

processed.add(message);
console.log(processed.has(message)); // true
~~~

WeakSets accept objects and non-registered symbols where supported. Primitive values such as strings and numbers cannot be added:

~~~js
// processed.add("done"); // TypeError
~~~

## WeakSet is not iterable

~~~js
const visited = new WeakSet();
const page = { path: "/home" };
visited.add(page);

console.log(visited.has(page)); // true
~~~

A WeakSet has no size property and cannot be looped over or converted to an array. This limitation is connected to garbage collection: the collection does not keep a reference alive just so it can be listed later.

## When a normal Set is better

Use Set when values may be primitive, or when you need to iterate, count, or clear values. Use WeakSet when you only need to associate membership with object lifetimes.

## Exercises with solutions

### Exercise 1

Track whether an object has been handled.

~~~js
const handled = new WeakSet();
const request = { id: "req-1" };
handled.add(request);
console.log(handled.has(request)); // true
~~~

### Exercise 2

Can the string "request" be added to a WeakSet? No, WeakSet entries must be weakly held object-like keys.

~~~js
const seenObjects = new WeakSet();
const objectEntry = {};
seenObjects.add(objectEntry);
console.log(seenObjects.has(objectEntry)); // true
~~~

## Coding challenge - Avoid processing one object twice

Use membership to prevent the same message object from being processed twice:

~~~js
const alreadyProcessed = new WeakSet();

function process(message) {
    if (alreadyProcessed.has(message)) {
        return "Skipped duplicate";
    }

    alreadyProcessed.add(message);
    return "Processed " + message.id;
}

const item = { id: 7 };
console.log(process(item)); // Processed 7
console.log(process(item)); // Skipped duplicate
~~~

## Key takeaways

- WeakSet tracks object membership without keeping entries alive by itself.
- It is not iterable and has no size property.
- Use it only when membership checks are enough.
- Choose Set when you need primitive values, iteration, or a count.

| Previous | Next |
| --- | --- |
| [Combine and Compare Sets](076-combine-and-compare-sets.md) | [Review JavaScript Set Tools](078-review-javascript-set-tools.md) |
## References

- [WeakSet](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakSet)
