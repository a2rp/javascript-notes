# Chapter 068 - Change Arrays with Common Methods

| Previous | Next |
| --- | --- |
| [Create Arrays Safely](067-create-arrays-safely.md) | [Find Values in JavaScript Arrays](069-find-values-in-javascript-arrays.md) |

Array methods can add, remove, combine, or copy items. Some methods mutate the original array, while others return a new array. Knowing the difference prevents accidental changes.

## Add and remove at either end

~~~js
const items = ["b"];
items.push("c"); // ["b", "c"]
items.unshift("a"); // ["a", "b", "c"]

const first = items.shift(); // remove "a"
const last = items.pop(); // remove "c"
console.log(items); // ["b"]
~~~

push and unshift return the new length. pop and shift return the removed item.

## Insert or remove with splice

~~~js
const colors = ["red", "blue"];
colors.splice(1, 0, "green");
console.log(colors); // ["red", "green", "blue"]

const removed = colors.splice(0, 1);
console.log(removed); // ["red"]
console.log(colors); // ["green", "blue"]
~~~

splice(start, deleteCount, items...) mutates the array.

## Copy a portion with slice

~~~js
const letters = ["a", "b", "c", "d"];
const middle = letters.slice(1, 3);

console.log(middle); // ["b", "c"]
console.log(letters); // original remains unchanged
~~~

The ending index is not included. Negative indexes count from the end.

## Combine arrays with concat

~~~js
const front = ["a", "b"];
const back = ["c"];
const combined = front.concat(back);

console.log(combined); // ["a", "b", "c"]
console.log(front); // ["a", "b"]
~~~

## Replace with a non-mutating method

Modern JavaScript includes toSpliced, which returns a changed copy:

~~~js
const original = ["a", "b", "c"];
const revised = original.toSpliced(1, 1, "B");

console.log(revised); // ["a", "B", "c"]
console.log(original); // ["a", "b", "c"]
~~~

Use methods supported by the target runtime. When unavailable, copy first with slice or spread and then mutate the copy.

## Exercises with solutions

### Exercise 1

Add "last" to the end and "first" to the beginning.

~~~js
const list = ["middle"];
list.push("last");
list.unshift("first");
console.log(list); // ["first", "middle", "last"]
~~~

### Exercise 2

Copy the second and third values without changing the source.

~~~js
const values = [10, 20, 30, 40];
const copy = values.slice(1, 3);
console.log(copy); // [20, 30]
console.log(values.length); // 4
~~~

## Coding challenge - Edit a playlist

Insert a song after the opening track, remove the final track, and preserve a copy of the original playlist:

~~~js
const playlist = ["Opening", "Finale"];
const original = playlist.slice();

playlist.splice(1, 0, "Middle");
playlist.pop();

console.log(playlist); // ["Opening", "Middle"]
console.log(original); // ["Opening", "Finale"]
~~~

## Key takeaways

- push, pop, shift, unshift, and splice mutate the original array.
- slice and concat return new arrays.
- Check a method's return value: some return removed items, others a new length or array.
- Use a copy when you need to preserve the original data.

| Previous | Next |
| --- | --- |
| [Create Arrays Safely](067-create-arrays-safely.md) | [Find Values in JavaScript Arrays](069-find-values-in-javascript-arrays.md) |
## References

- [Array methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#instance_methods)
