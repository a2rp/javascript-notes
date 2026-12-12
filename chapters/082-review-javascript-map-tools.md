# Chapter 082 - Review JavaScript Map Tools

| Previous | Next |
| --- | --- |
| [Use WeakMaps for Object Data](081-use-weakmaps-for-object-data.md) | [Control Repeated Work with JavaScript Loops](083-control-repeated-work-with-javascript-loops.md) |

Map collections associate keys with values. WeakMap provides similar lookups for object keys without iteration.

## Map essentials

~~~js
const preferences = new Map([
    ["theme", "dark"],
    ["fontSize", 16],
]);

preferences.set("theme", "light");
console.log(preferences.get("theme")); // light
console.log(preferences.has("fontSize")); // true
console.log(preferences.size); // 2
~~~

## Iterate Map entries

~~~js
for (const [key, value] of preferences) {
    console.log(key, value);
}
~~~

Map also provides keys(), values(), entries(), delete(), and clear().

## Map or WeakMap?

Choose Map if you need to enumerate entries, count them, or use primitive keys. Choose WeakMap for auxiliary values attached to object keys when the association should not keep those objects alive.

## Exercises with solutions

### Exercise 1

Count entries and read a stored value.

~~~js
const languages = new Map([["first", "JavaScript"], ["second", "Python"]]);
console.log(languages.size); // 2
console.log(languages.get("first")); // JavaScript
~~~

### Exercise 2

Use a Map to count repeated words.

~~~js
const counts = new Map();
for (const word of ["red", "blue", "red"]) {
    counts.set(word, (counts.get(word) ?? 0) + 1);
}
console.log(counts.get("red")); // 2
~~~

## Coding challenge - Build a visit counter

Count each page name and print the total number of distinct pages:

~~~js
const visits = new Map();
for (const page of ["home", "docs", "home", "about"]) {
    visits.set(page, (visits.get(page) ?? 0) + 1);
}

console.log(visits.get("home")); // 2
console.log(visits.size); // 3
~~~

## Key takeaways

- Map gives dynamic key-value storage with any key type and insertion order.
- Use set, get, has, delete, clear, and size for common operations.
- Map can be iterated; WeakMap cannot.
- Choose between Map and WeakMap based on key types and whether entries must be enumerable.

| Previous | Next |
| --- | --- |
| [Use WeakMaps for Object Data](081-use-weakmaps-for-object-data.md) | [Control Repeated Work with JavaScript Loops](083-control-repeated-work-with-javascript-loops.md) |
## References

- [Map reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
