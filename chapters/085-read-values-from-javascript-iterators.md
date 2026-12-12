# Chapter 085 - Read Values from JavaScript Iterators

| Previous | Next |
| --- | --- |
| [Loop Through JavaScript Iterables](084-loop-through-javascript-iterables.md) | [Generate Values on Demand](086-generate-values-on-demand.md) |

An iterator is an object that produces values one at a time. Its next method returns an object with a value and a done flag.

## Use a built-in iterator

~~~js
const colors = ["red", "blue"];
const iterator = colors[Symbol.iterator]();

console.log(iterator.next()); // { value: "red", done: false }
console.log(iterator.next()); // { value: "blue", done: false }
console.log(iterator.next()); // { value: undefined, done: true }
~~~

When done is true, iteration has finished.

## for...of consumes the protocol

~~~js
const letters = ["a", "b"];
for (const letter of letters) {
    console.log(letter);
}
~~~

The loop obtains an iterator and repeatedly calls next until done becomes true.

## Create a simple iterator

~~~js
function makeCountIterator(limit) {
    let current = 1;

    return {
        next() {
            if (current <= limit) {
                return { value: current++, done: false };
            }
            return { value: undefined, done: true };
        },
    };
}

const count = makeCountIterator(2);
console.log(count.next()); // { value: 1, done: false }
console.log(count.next()); // { value: 2, done: false }
console.log(count.next()); // done: true
~~~

This object is an iterator. To make it iterable too, its Symbol.iterator method should return an iterator, often itself.

## Iterators have state

~~~js
const iterator2 = [10, 20][Symbol.iterator]();
console.log(iterator2.next().value); // 10
console.log(iterator2.next().value); // 20
~~~

Once consumed, an iterator usually remembers its position. Create a new iterator to start again.

## Exercises with solutions

### Exercise 1

Read the first value from a string iterator.

~~~js
const letters2 = "hi"[Symbol.iterator]();
console.log(letters2.next().value); // h
~~~

### Exercise 2

Call next until the array iterator is complete.

~~~js
const values = [4][Symbol.iterator]();
console.log(values.next()); // { value: 4, done: false }
console.log(values.next()); // { value: undefined, done: true }
~~~

## Coding challenge - Make a countdown iterator

Produce values from start down to 1, then signal completion:

~~~js
function countdown(start) {
    let current = start;
    return {
        next() {
            if (current > 0) {
                return { value: current--, done: false };
            }
            return { value: undefined, done: true };
        },
    };
}

const timer = countdown(2);
console.log(timer.next().value); // 2
console.log(timer.next().value); // 1
console.log(timer.next().done); // true
~~~

## Key takeaways

- An iterator has a next method.
- Each call returns an object containing value and done.
- Iteration ends when done is true.
- Iterators keep state and are usually consumed once.

| Previous | Next |
| --- | --- |
| [Loop Through JavaScript Iterables](084-loop-through-javascript-iterables.md) | [Generate Values on Demand](086-generate-values-on-demand.md) |
## References

- [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator)
