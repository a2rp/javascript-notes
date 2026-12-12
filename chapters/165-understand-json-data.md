# Chapter 165 - Understand JSON Data

| Previous | Next |
| --- | --- |
| [Request Data with Fetch](164-request-data-with-fetch.md) | [Write Valid JSON Syntax](166-write-valid-json-syntax.md) |

JSON means JavaScript Object Notation. It is a text format used to store and exchange structured data. Many languages can read and write JSON, so it is useful for APIs and configuration files.

## A JSON document

~~~json
{
    "id": 42,
    "name": "Mira",
    "active": true,
    "skills": ["HTML", "CSS", "JavaScript"]
}
~~~

JSON text is not itself a JavaScript object. Parse it into a JavaScript value before using object properties, and stringify a JavaScript value before sending or storing it as JSON text.

~~~js
const jsonText = '{"name":"Mira","active":true}';
const person = JSON.parse(jsonText);
console.log(person.name);

const savedText = JSON.stringify(person);
~~~

JSON files usually use `.json` and the media type `application/json`. JSON is text only and is not limited to JavaScript.

## A round trip

~~~js
const settings = { theme: "dark", fontSize: 18 };
const text = JSON.stringify(settings);
const restoredSettings = JSON.parse(text);
console.log(restoredSettings.theme); // "dark"
~~~

Only serialize data from trusted, expected shapes. Parsing does not validate that required fields exist or have the types your app expects.

## Exercises with answers

1. **Is JSON a JavaScript object?** No, JSON is text that can represent data.
2. **What converts JSON text into a JavaScript value?** `JSON.parse()`.
3. **What converts a JavaScript value to JSON text?** `JSON.stringify()`.

### Coding challenge with solution

Parse a JSON record and show a welcome message.

~~~js
const customerText = '{"name":"Mira","city":"Pune"}';
const customer = JSON.parse(customerText);
const welcome = document.querySelector("#welcome");
welcome.textContent = `Welcome, ${customer.name} from ${customer.city}.`;
~~~

| Previous | Next |
| --- | --- |
| [Request Data with Fetch](164-request-data-with-fetch.md) | [Write Valid JSON Syntax](166-write-valid-json-syntax.md) |
## References

- [JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)
