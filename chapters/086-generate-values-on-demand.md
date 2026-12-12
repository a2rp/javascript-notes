# Chapter 086 - Generate Values on Demand

| Previous | Next |
| --- | --- |
| [Read Values from JavaScript Iterators](085-read-values-from-javascript-iterators.md) | [Use JavaScript Math Tools](087-calculate-with-javascript-math.md) |

A generator function can pause and later continue. It uses function* syntax and yield to produce values on demand. Calling it returns a generator, which is both an iterator and an iterable.

## Create a generator

~~~js
function* steps() {
    yield "plan";
    yield "build";
    yield "review";
}

const plan = steps();
console.log(plan.next()); // { value: "plan", done: false }
console.log(plan.next()); // { value: "build", done: false }
console.log(plan.next()); // { value: "review", done: false }
console.log(plan.next()); // done: true
~~~

The function pauses at each yield and resumes at the next next call.

## Use for...of

~~~js
function* ids() {
    yield 101;
    yield 102;
}

for (const id of ids()) {
    console.log(id);
}
~~~

## Generate values from input

~~~js
function* countFrom(start) {
    let value = start;
    while (true) {
        yield value;
        value += 1;
    }
}

const counter = countFrom(5);
console.log(counter.next().value); // 5
console.log(counter.next().value); // 6
~~~

An infinite generator is safe when consumers stop intentionally. Do not convert an infinite sequence to an array.

## yield* delegates to another iterable

~~~js
function* allLetters() {
    yield* ["a", "b"];
    yield "c";
}

console.log([...allLetters()]); // ["a", "b", "c"]
~~~

## Return ends the generator

~~~js
function* oneValue() {
    yield "visible";
    return "final result";
}

const iterator = oneValue();
console.log(iterator.next()); // visible, done false
console.log(iterator.next()); // final result, done true
~~~

for...of does not include the return value as an item.

## Exercises with solutions

### Exercise 1

Create a generator for three weekdays.

~~~js
function* weekdays() {
    yield "Monday";
    yield "Tuesday";
    yield "Wednesday";
}

console.log([...weekdays()]);
~~~

### Exercise 2

Generate the first four multiples of 3.

~~~js
function* multiplesOfThree() {
    for (let n = 1; n <= 4; n += 1) {
        yield n * 3;
    }
}

console.log([...multiplesOfThree()]); // [3, 6, 9, 12]
~~~

## Coding challenge - Create a page batch

Yield page numbers from 1 up to a supplied limit:

~~~js
function* pageNumbers(limit) {
    for (let page = 1; page <= limit; page += 1) {
        yield page;
    }
}

console.log([...pageNumbers(3)]); // [1, 2, 3]
~~~

## Key takeaways

- Generator functions use function* and pause at yield.
- Calling a generator returns an iterator.
- for...of can consume generator values.
- yield* delegates to an iterable, and return ends the generator.

| Previous | Next |
| --- | --- |
| [Read Values from JavaScript Iterators](085-read-values-from-javascript-iterators.md) | [Use JavaScript Math Tools](087-calculate-with-javascript-math.md) |
## References

- [Generators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_generators)
