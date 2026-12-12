# Chapter 080 - Use JavaScript Map Methods

| Previous | Next |
| --- | --- |
| [Store Keyed Data in JavaScript Maps](079-store-keyed-data-in-javascript-maps.md) | [Use WeakMaps for Private Object Data](081-use-weakmaps-for-object-data.md) |

Map methods let a program set, read, check, remove, clear, and iterate over key-value entries.

## Set and get entries

~~~js
const inventory = new Map();
inventory.set("pens", 12);
inventory.set("books", 5);

console.log(inventory.get("pens")); // 12
console.log(inventory.get("missing")); // undefined
~~~

Calling set with an existing key replaces its value:

~~~js
inventory.set("pens", 10);
console.log(inventory.get("pens")); // 10
~~~

## Check, delete, and clear

~~~js
console.log(inventory.has("books")); // true
inventory.delete("books");
console.log(inventory.has("books")); // false
console.log(inventory.size); // 1
~~~

~~~js
inventory.clear();
console.log(inventory.size); // 0
~~~

## Iterate entries

~~~js
const profile = new Map([
    ["name", "Ari"],
    ["level", 3],
]);

for (const [key, value] of profile) {
    console.log(key + ": " + value);
}
~~~

Map iteration follows insertion order. Use keys(), values(), or entries() when a specific part is needed:

~~~js
console.log([...profile.keys()]); // ["name", "level"]
console.log([...profile.values()]); // ["Ari", 3]
~~~

## Convert between Map and arrays

~~~js
const pairs = [...profile];
const restored = new Map(pairs);
console.log(restored.get("name")); // Ari
~~~

## Exercises with solutions

### Exercise 1

Set and read a color value.

~~~js
const theme = new Map();
theme.set("accent", "violet");
console.log(theme.get("accent")); // violet
~~~

### Exercise 2

Print all values from the Map.

~~~js
const counts = new Map([["apples", 3], ["pears", 2]]);
for (const value of counts.values()) {
    console.log(value); // 3, then 2
}
~~~

## Coding challenge - Update a supply list

Change one stock count, remove an unavailable product, and print the remaining entries:

~~~js
const stock = new Map([["paper", 8], ["ink", 2]]);
stock.set("paper", 10);
stock.delete("ink");

for (const [item, count] of stock) {
    console.log(item + ": " + count); // paper: 10
}
~~~

## Key takeaways

- set adds or updates; get reads; has checks membership.
- delete removes one entry and clear removes all entries.
- size reports the number of key-value pairs.
- Maps are iterable in insertion order.

| Previous | Next |
| --- | --- |
| [Store Keyed Data in JavaScript Maps](079-store-keyed-data-in-javascript-maps.md) | [Use WeakMaps for Private Object Data](081-use-weakmaps-for-object-data.md) |
## References

- [Map methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map#instance_methods)
