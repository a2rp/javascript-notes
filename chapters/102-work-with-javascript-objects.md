# Chapter 102 - Work with JavaScript Objects

| Previous | Next |
| --- | --- |
| [Recognize JavaScript Primitive Values](101-recognize-javascript-primitive-values.md) | [Create Unique Symbol Values](103-create-unique-symbol-values.md) |

Objects group related properties under one value. A property can store data or a function.

## Create and read properties

~~~js
const book = {
    title: "Small Worlds",
    pages: 144,
    isAvailable: true,
};

console.log(book.title);
console.log(book["pages"]);
~~~

Use dot notation when the property name is known and valid as an identifier. Bracket notation works with dynamic names or names stored in variables.

~~~js
const field = "isAvailable";
console.log(book[field]);
~~~

## Update, add, and remove properties

~~~js
book.pages = 160;
book.author = "Mira Sen";
delete book.isAvailable;
~~~

An object declared with `const` cannot be reassigned, but its properties can be changed. Use `Object.freeze()` when a shallow, read-only object is needed.

## Methods and nested objects

~~~js
const cart = {
    owner: "Ari",
    item: { name: "Pen", price: 2 },
    total() {
        return this.item.price;
    },
};

console.log(cart.total()); // 2
~~~

`this` in this method refers to the object used to call it. Arrow functions do not create their own `this`, so regular method syntax is a clearer fit for methods that use `this`.

## Objects are references

~~~js
const first = { count: 1 };
const second = first;
second.count = 2;
console.log(first.count); // 2
~~~

Both variables refer to the same object. Copying with spread makes a shallow copy:

~~~js
const copy = { ...first };
~~~

Nested objects remain shared in a shallow copy.

## Exercises

1. Create a `recipe` object with a name, preparation time, and ingredient array.
2. Read one property using dot notation and another using bracket notation.
3. Explain what happens when two variables refer to the same object.

### Coding challenge

Create a book object with a method that returns a readable summary.

~~~js
const book = {
    title: "The Quiet Map",
    author: "N. Rao",
    pages: 208,
    summary() {
        return `${this.title} by ${this.author} has ${this.pages} pages.`;
    },
};

console.log(book.summary());
~~~

| Previous | Next |
| --- | --- |
| [Recognize JavaScript Primitive Values](101-recognize-javascript-primitive-values.md) | [Create Unique Symbol Values](103-create-unique-symbol-values.md) |
## References

- [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
