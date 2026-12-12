# Chapter 081 - Use WeakMaps for Object Data

| Previous | Next |
| --- | --- |
| [Use JavaScript Map Methods](080-use-javascript-map-methods.md) | [Review JavaScript Map Tools](082-review-javascript-map-tools.md) |

WeakMap stores key-value pairs where keys are weakly held objects. It is useful for associating extra data with an object without keeping that object alive only because it appears in the collection.

## Store data with an object key

~~~js
const metadata = new WeakMap();
const element = { id: "panel-1" };

metadata.set(element, { opened: true });
console.log(metadata.get(element).opened); // true
~~~

If the object is no longer reachable elsewhere, the garbage collector can reclaim it and its WeakMap entry.

## WeakMap accepts only object keys

~~~js
const privateData = new WeakMap();
const account = {};

privateData.set(account, "internal note");
// privateData.set("account", "internal note"); // TypeError
~~~

Primitive keys cannot be collected by object reachability, so they are not accepted as WeakMap keys.

## WeakMap is not iterable

WeakMap has no size property and does not expose its keys or values for iteration. This avoids making garbage collection state observable.

~~~js
console.log(privateData.has(account)); // true
privateData.delete(account);
console.log(privateData.has(account)); // false
~~~

Use a regular Map when the program must enumerate, count, or clear entries. WeakMap is not a general replacement for Map.

## Use case - external metadata

~~~js
const cache = new WeakMap();

function getInfo(object) {
    if (!cache.has(object)) {
        cache.set(object, { createdAt: Date.now() });
    }
    return cache.get(object);
}

const node = {};
console.log(getInfo(node).createdAt);
~~~

## Exercises with solutions

### Exercise 1

Store and retrieve metadata for an object.

~~~js
const notes = new WeakMap();
const topic = { name: "Maps" };
notes.set(topic, "review methods");
console.log(notes.get(topic)); // review methods
~~~

### Exercise 2

Which collection supports listing all entries? Map does. WeakMap does not.

~~~js
const regular = new Map([["name", "Ari"]]);
console.log([...regular]); // [["name", "Ari"]]
~~~

## Coding challenge - Associate status without changing a record

Track processing status externally instead of adding fields to each object:

~~~js
const statusByJob = new WeakMap();
const job = { id: 12 };

statusByJob.set(job, "complete");
console.log(statusByJob.get(job)); // complete
~~~

## Key takeaways

- WeakMap associates values with object keys.
- It is not iterable and has no size property.
- Use WeakMap for auxiliary data tied to object lifetimes.
- Use Map when entries need enumeration or primitive keys.

| Previous | Next |
| --- | --- |
| [Use JavaScript Map Methods](080-use-javascript-map-methods.md) | [Review JavaScript Map Tools](082-review-javascript-map-tools.md) |
## References

- [WeakMap](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)
