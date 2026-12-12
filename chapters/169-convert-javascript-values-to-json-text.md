# Chapter 169 - Convert JavaScript Values to JSON Text

| Previous | Next |
| --- | --- |
| [Parse JSON into JavaScript Values](168-parse-json-into-javascript-values.md) | [Load and Send JSON Data](170-load-and-send-json-data.md) |

`JSON.stringify(value)` converts a JSON-compatible JavaScript value into JSON text. The text can be stored in a file, sent in a request, or saved in browser storage.

## Convert and format

~~~js
const book = { title: "Small Steps", pages: 120 };
const compact = JSON.stringify(book);
const readable = JSON.stringify(book, null, 2);
console.log(readable);
~~~

The second argument is an optional replacer. An array selects properties; a function transforms values.

~~~js
const member = { name: "Lena", email: "lena@example.com", role: "reader" };
const publicText = JSON.stringify(member, ["name", "role"]);
~~~

## Values that are not preserved

JSON has no direct representation for functions, `undefined`, symbols, `BigInt`, or circular references. Some unsupported values are omitted or converted to `null`; `BigInt` and circular structures throw. A `Date` becomes a string. Convert values intentionally if exact data matters.

~~~js
const values = { name: "Lena", missing: undefined, score: NaN };
console.log(JSON.stringify(values)); // {"name":"Lena","score":null}
~~~

## Store JSON text

~~~js
const preferences = { theme: "dark" };
localStorage.setItem("preferences", JSON.stringify(preferences));

const savedText = localStorage.getItem("preferences");
const savedPreferences = savedText ? JSON.parse(savedText) : { theme: "light" };
~~~

Treat persisted text as input because it can become stale or malformed.

## Exercises with answers

1. **What type does `JSON.stringify()` return?** A string, or `undefined` for some unsupported top-level values.
2. **What does the `space` argument do?** Adds indentation to make JSON text readable.
3. **What happens to an undefined object property?** It is omitted from the JSON text.

### Coding challenge with solution

Save and restore a reading progress record.

~~~js
const progress = { chapter: 12, completed: true };
const progressText = JSON.stringify(progress);
localStorage.setItem("reading-progress", progressText);

const restoredText = localStorage.getItem("reading-progress");
const restored = restoredText ? JSON.parse(restoredText) : { chapter: 1, completed: false };
console.log(restored.chapter);
~~~

| Previous | Next |
| --- | --- |
| [Parse JSON into JavaScript Values](168-parse-json-into-javascript-values.md) | [Load and Send JSON Data](170-load-and-send-json-data.md) |
## References

- [JSON.stringify()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)
