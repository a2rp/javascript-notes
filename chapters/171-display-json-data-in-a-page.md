# Chapter 171 - Display JSON Data in a Page

| Previous | Next |
| --- | --- |
| [Load and Send JSON Data](170-load-and-send-json-data.md) | [Compare JSON and XML](172-compare-json-and-xml.md) |

After JSON is parsed, JavaScript can read properties and build page content from values. Use `textContent` for text, especially when data comes from a server or user.

## Display object properties

~~~js
const profile = { name: "Mira", city: "Pune" };
document.querySelector("#profile").textContent = `${profile.name} - ${profile.city}`;
~~~

Printing an object directly often shows `[object Object]`. Use `JSON.stringify()` for a readable data preview or select the properties that make sense for the page.

~~~js
const preview = document.querySelector("#json-preview");
preview.textContent = JSON.stringify(profile, null, 2);
~~~

## Build a list from an array

~~~js
const topics = ["Window", "Fetch", "JSON"];
const list = document.querySelector("#topics");

for (const topic of topics) {
    const item = document.createElement("li");
    item.textContent = topic;
    list.append(item);
}
~~~

For arrays of objects, create one row or list item per record and set each field through text nodes. Do not insert untrusted values with `innerHTML`.

## Exercises with answers

1. **What is a safe property for showing a JSON value as text?** `textContent`.
2. **Why might direct object display show `[object Object]`?** The default object string conversion does not list its properties.
3. **How can an array of records become a list?** Loop through it, create an `<li>` for each record, and append it.

### Coding challenge with solution

Render a JSON array of books into a list safely.

~~~js
const books = [
    { title: "River Maps", author: "Asha" },
    { title: "Quiet Machines", author: "Dev" },
];
const bookList = document.querySelector("#books");

for (const book of books) {
    const item = document.createElement("li");
    item.textContent = `${book.title} by ${book.author}`;
    bookList.append(item);
}
~~~

| Previous | Next |
| --- | --- |
| [Load and Send JSON Data](170-load-and-send-json-data.md) | [Compare JSON and XML](172-compare-json-and-xml.md) |
## References

- [Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
