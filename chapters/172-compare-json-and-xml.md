# Chapter 172 - Compare JSON and XML

| Previous | Next |
| --- | --- |
| [Display JSON Data in a Page](171-display-json-data-in-a-page.md) | [Understand Web APIs](173-understand-web-apis.md) |

JSON and XML are text formats that can represent structured data. JSON uses objects and arrays. XML uses named elements and attributes. Both can describe the same information, and the best choice depends on the systems and tools involved.

## Compare the shapes

~~~json
{
    "team": "North",
    "members": ["Mira", "Sol"]
}
~~~

~~~xml
<team name="North">
    <member>Mira</member>
    <member>Sol</member>
</team>
~~~

JSON maps naturally to JavaScript data and is common in web APIs. XML has explicit start and end tags, attributes, namespaces, and a mature ecosystem for document formats.

## Read XML in a browser

When an API returns XML text, `DOMParser` can turn it into a document. Check for parser errors before reading elements.

~~~js
const xmlText = "<book><title>River Maps</title></book>";
const xmlDocument = new DOMParser().parseFromString(xmlText, "application/xml");
const parseError = xmlDocument.querySelector("parsererror");

if (parseError) {
    throw new Error("The XML document could not be parsed.");
}

console.log(xmlDocument.querySelector("title")?.textContent);
~~~

Use `textContent` when displaying parsed values. Do not treat external XML as trusted HTML.

## Exercises with answers

1. **Which format uses object and array notation?** JSON.
2. **Which format uses nested tags and can include attributes?** XML.
3. **What browser API can parse XML text?** `DOMParser`.

### Coding challenge with solution

Parse a simple XML book and display its title.

~~~js
const source = "<book><title>Quiet Machines</title></book>";
const bookDocument = new DOMParser().parseFromString(source, "application/xml");
const title = bookDocument.querySelector("title")?.textContent;
const output = document.querySelector("#book-title");
output.textContent = title ?? "Book title is unavailable.";
~~~

| Previous | Next |
| --- | --- |
| [Display JSON Data in a Page](171-display-json-data-in-a-page.md) | [Understand Web APIs](173-understand-web-apis.md) |
## References

- [XML introduction](https://developer.mozilla.org/en-US/docs/Web/XML)
