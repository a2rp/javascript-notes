| [Previous: Handle XMLHttpRequest Responses](264-handle-xmlhttprequest-responses.md) | [Next: Connect Browser Requests to PHP](266-connect-browser-requests-to-php.md) |
| --- | ---: |

# 265 - Read XML from a Request

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapters 263 and 264, plus basic XML.  
**Core idea:** A browser can parse an XML response into a document tree, then find elements and read their text.

## Example XML document

~~~xml
<catalog>
    <book id="b1">
        <title>Small Web Projects</title>
        <author>Mina</author>
    </book>
</catalog>
~~~

## Request XML with XMLHttpRequest

~~~js
const request = new XMLHttpRequest();
request.onload = () => {
    if (request.status < 200 || request.status >= 300) {
        console.error(`HTTP ${request.status}`);
        return;
    }

    const xml = request.responseXML;
    const title = xml?.querySelector("book title")?.textContent;
    document.querySelector("#title").textContent = title ?? "Title unavailable";
};
request.open("GET", "/data/catalog.xml", true);
request.send();
~~~

The server should return XML with the correct content type. `responseXML` can be `null` when the response is unavailable or cannot be parsed.

## Parse XML text explicitly

~~~js
const parser = new DOMParser();
const xml = parser.parseFromString(xmlText, "application/xml");
if (xml.querySelector("parsererror")) {
    throw new Error("The XML document is invalid");
}
~~~

When traversing XML, inspect elements and attributes rather than relying on whitespace text nodes. Use safe text insertion when showing values.

## Solved review

1. **What does `responseXML` provide?** A parsed document when the response can be interpreted as XML.
2. **Why might `responseXML` be null?** The request failed or the response could not be parsed as XML.
3. **How can code check XML text parsing errors?** Look for a `parsererror` element after `DOMParser` parses the text.

## Solved exercise

Read all book titles from an XML document:

~~~js
const titles = Array.from(xml.querySelectorAll("book title"), (node) => node.textContent.trim());
console.log(titles);
~~~

The result is a JavaScript array of title strings.

## Solved coding challenge

Render each book title as a list item without interpreting it as HTML:

~~~js
const list = document.querySelector("#books");
xml.querySelectorAll("book title").forEach((node) => {
    const item = document.createElement("li");
    item.textContent = node.textContent.trim();
    list.append(item);
});
~~~

Each title becomes plain text inside a newly created list item.

| [Previous: Handle XMLHttpRequest Responses](264-handle-xmlhttprequest-responses.md) | [Next: Connect Browser Requests to PHP](266-connect-browser-requests-to-php.md) |
| --- | ---: |
## References

- [XML introduction](https://developer.mozilla.org/en-US/docs/Web/XML)
