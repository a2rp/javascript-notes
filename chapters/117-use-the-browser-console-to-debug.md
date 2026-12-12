# Chapter 117 - Use the Browser Console to Debug

| Previous | Next |
| --- | --- |
| [Debug JavaScript Systematically](116-debug-javascript-systematically.md) | [Pause Code with Breakpoints](118-pause-code-with-breakpoints.md) |

The browser console displays JavaScript errors and lets you inspect values while a page runs. Open developer tools from the browser menu or by right-clicking the page and selecting Inspect, then choose Console.

## Log values

~~~js
const item = "Notebook";
const quantity = 3;
console.log("Adding item:", item, "quantity:", quantity);
~~~

Passing several values gives them separate, inspectable entries. You can also log an object with meaningful field names:

~~~js
console.log({ item, quantity, lineTotal: quantity * 4 });
~~~

## Choose a useful console method

~~~js
console.info("The page is ready.");
console.warn("The image is missing an optional caption.");
console.error("The request could not be completed.");
~~~

Use `console.warn()` and `console.error()` to make different levels of concern visible. They do not replace proper error handling.

## Inspect a collection with table

~~~js
const books = [
    { title: "River Glass", pages: 180 },
    { title: "Cloud Atlas", pages: 240 },
];

console.table(books);
~~~

`console.table()` can make arrays of objects easier to scan. Browser consoles may display objects interactively, so expand an object to inspect its properties.

## Group related output

~~~js
console.group("Checkout");
console.log("Items:", 2);
console.log("Subtotal:", 18);
console.groupEnd();
~~~

Groups help keep logs from a multi-step operation together. Avoid excessive logs in finished code because they can expose data or clutter the console.

## Exercises with answers

1. **Which method is useful for displaying an array of objects in columns?**

   `console.table()`.

2. **How can you log several related values in one readable record?**

   Log an object, for example `console.log({ item, quantity })`.

3. **Does `console.error()` catch an exception?**

   No. It only writes an error-styled message to the console.

### Coding challenge with solution

Log each order line as a table and print its total.

~~~js
const order = [
    { name: "Tea", quantity: 2, unitPrice: 3 },
    { name: "Bread", quantity: 1, unitPrice: 4 },
];

const rows = order.map((line) => ({
    ...line,
    total: line.quantity * line.unitPrice,
}));

console.table(rows);
console.log("Order total:", rows.reduce((sum, line) => sum + line.total, 0));
~~~

| Previous | Next |
| --- | --- |
| [Debug JavaScript Systematically](116-debug-javascript-systematically.md) | [Pause Code with Breakpoints](118-pause-code-with-breakpoints.md) |
## References

- [Console API](https://developer.mozilla.org/en-US/docs/Web/API/Console)
