# Chapter 079 - Store Keyed Data in JavaScript Maps

| Previous | Next |
| --- | --- |
| [Review JavaScript Set Tools](078-review-javascript-set-tools.md) | [Use JavaScript Map Methods](080-use-javascript-map-methods.md) |

A Map stores key-value pairs. Unlike an ordinary object, a Map can use values of any type as keys and provides methods for adding, reading, and counting entries.

## Create a Map

~~~js
const prices = new Map([
    ["tea", 3],
    ["bread", 4],
]);

console.log(prices.size); // 2
~~~

## Use different key types

~~~js
const data = new Map();
const userKey = { id: 7 };

data.set("status", "active");
data.set(1, "one");
data.set(userKey, { name: "Ari" });

console.log(data.get("status")); // active
console.log(data.get(1)); // one
console.log(data.get(userKey).name); // Ari
~~~

Object keys use identity. A different object with the same fields is not the same key.

## Map compared with object

Use an object for a record with known string or symbol property names. Use Map for a collection of dynamic key-value entries, especially when keys are not strings.

~~~js
const record = { name: "Ari", level: 2 };
const lookup = new Map();
lookup.set(record, "learner record");
~~~

Map preserves insertion order when iterated and provides a reliable size property.

## Initialize from pairs

Each entry is a two-item array containing its key and value:

~~~js
const settings = new Map([
    ["theme", "dark"],
    ["fontSize", 16],
]);

console.log(settings.get("fontSize")); // 16
~~~

## Exercises with solutions

### Exercise 1

Create a Map of two currencies and read one value.

~~~js
const rates = new Map([["USD", 1], ["EUR", 0.92]]);
console.log(rates.get("EUR")); // 0.92
~~~

### Exercise 2

Use an object as a key.

~~~js
const key = { room: 4 };
const rooms = new Map([[key, "quiet"]]);
console.log(rooms.get(key)); // quiet
~~~

## Coding challenge - Track project ownership

Store owners by project object and retrieve the owner using the same key:

~~~js
const project = { slug: "notes-app" };
const owners = new Map();
owners.set(project, "Mina");

console.log(owners.get(project)); // Mina
console.log(owners.size); // 1
~~~

## Key takeaways

- Map stores key-value pairs with keys of any type.
- Map preserves insertion order and reports its entry count with size.
- Object keys are compared by identity.
- Use objects for records and Maps for dynamic keyed collections.

| Previous | Next |
| --- | --- |
| [Review JavaScript Set Tools](078-review-javascript-set-tools.md) | [Use JavaScript Map Methods](080-use-javascript-map-methods.md) |
## References

- [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
