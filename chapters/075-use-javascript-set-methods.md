# Chapter 075 - Use JavaScript Set Methods

| Previous | Next |
| --- | --- |
| [Store Unique Values in JavaScript Sets](074-store-unique-values-in-javascript-sets.md) | [Combine and Compare Sets](076-combine-and-compare-sets.md) |

Set methods add, remove, and check values. The size property reports how many unique values the Set currently stores.

## Add values

~~~js
const skills = new Set();
skills.add("HTML");
skills.add("CSS");
skills.add("HTML");

console.log(skills.size); // 2
~~~

add returns the Set, so calls can be chained:

~~~js
skills.add("JavaScript").add("Accessibility");
~~~

## Check and delete

~~~js
const permissions = new Set(["read", "write"]);

console.log(permissions.has("read")); // true
permissions.delete("write");
console.log(permissions.has("write")); // false
~~~

delete returns true when a value was present and removed, otherwise false.

## Clear all values

~~~js
const cache = new Set([1, 2, 3]);
cache.clear();
console.log(cache.size); // 0
~~~

## Iterate over a Set

~~~js
const colors = new Set(["red", "green", "blue"]);
colors.forEach((color) => console.log(color));

for (const color of colors) {
    console.log(color);
}
~~~

values and keys both return iterators over the Set's values. keys exists for API consistency with Map.

## Convert to arrays

~~~js
const unique = new Set(["a", "b", "a"]);
const list = Array.from(unique);
console.log(list); // ["a", "b"]
~~~

## Exercises with solutions

### Exercise 1

Add a value only if it is not already included. Set.add handles this automatically.

~~~js
const labels = new Set(["draft"]);
labels.add("published").add("draft");
console.log(labels.size); // 2
~~~

### Exercise 2

Remove a value and verify it is gone.

~~~js
const ids = new Set([10, 20]);
console.log(ids.delete(10)); // true
console.log(ids.has(10)); // false
~~~

## Coding challenge - Track active filters

Add and remove filters, then turn the remaining Set into a display list:

~~~js
const filters = new Set(["recent"]);
filters.add("popular");
filters.add("recent");
filters.delete("popular");

console.log([...filters]); // ["recent"]
~~~

## Key takeaways

- add inserts a unique value and returns the Set.
- has checks membership; delete removes a value.
- clear empties a Set and size counts its values.
- Use for...of, forEach, or Array.from to process its values.

| Previous | Next |
| --- | --- |
| [Store Unique Values in JavaScript Sets](074-store-unique-values-in-javascript-sets.md) | [Combine and Compare Sets](076-combine-and-compare-sets.md) |
## References

- [Set methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set#instance_methods)
