# Chapter 074 - Store Unique Values in JavaScript Sets

| Previous | Next |
| --- | --- |
| [Use const with JavaScript Arrays](073-use-const-with-javascript-arrays.md) | [Use JavaScript Set Methods](075-use-javascript-set-methods.md) |

A Set stores unique values. Adding the same value more than once does not create a duplicate. Sets are useful for membership checks and removing duplicate primitive values.

## Create a Set

~~~js
const tags = new Set(["html", "css", "html"]);
console.log(tags.size); // 2
~~~

The Set preserves insertion order for iteration:

~~~js
for (const tag of tags) {
    console.log(tag);
}
~~~

## Uniqueness and equality

~~~js
const ids = new Set();
ids.add(4);
ids.add(4);
ids.add("4");

console.log(ids.size); // 2
~~~

The number 4 and string "4" are different values. Set treats NaN as the same value as NaN.

For objects, uniqueness is based on identity, not matching fields:

~~~js
const records = new Set([{ id: 1 }, { id: 1 }]);
console.log(records.size); // 2
~~~

Those are two separately created objects. To deduplicate records by a field, use a Map or an explicit transformation.

## Convert an array to unique values

~~~js
const input = ["red", "blue", "red", "green"];
const uniqueColors = [...new Set(input)];

console.log(uniqueColors); // ["red", "blue", "green"]
~~~

## When to use a Set

Choose a Set when you need a collection of unique values or frequent membership checks. Choose an array when positions, duplicates, or index-based access matter.

## Exercises with solutions

### Exercise 1

How many values remain after duplicates are removed?

~~~js
const values = new Set([1, 1, 2, 3, 3]);
console.log(values.size); // 3
~~~

### Exercise 2

Create an array of unique labels.

~~~js
const labels = ["new", "open", "new"];
console.log([...new Set(labels)]); // ["new", "open"]
~~~

## Coding challenge - Clean a list of visited pages

Preserve the first-seen order while removing duplicate page names:

~~~js
const visits = ["home", "docs", "home", "contact", "docs"];
const uniqueVisits = [...new Set(visits)];
console.log(uniqueVisits); // ["home", "docs", "contact"]
~~~

## Key takeaways

- Sets keep each unique value once.
- Set iteration follows insertion order.
- Primitive values are compared by value; objects are compared by identity.
- Convert an array through Set and spread to remove duplicate primitive values.

| Previous | Next |
| --- | --- |
| [Use const with JavaScript Arrays](073-use-const-with-javascript-arrays.md) | [Use JavaScript Set Methods](075-use-javascript-set-methods.md) |
## References

- [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
