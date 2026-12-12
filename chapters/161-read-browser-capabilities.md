# Chapter 161 - Read Browser Capabilities

| Previous | Next |
| --- | --- |
| [Work with Browser Session History](160-work-with-browser-session-history.md) | [Use Browser Dialogs Carefully](162-use-browser-dialogs-carefully.md) |

The `navigator` object exposes browser and device capabilities, including language preferences, network status hints, geolocation, and other APIs. Values can be incomplete or misleading, so use feature detection for behavior rather than guessing the browser from its user-agent string.

## Useful properties

~~~js
console.log(navigator.language);
console.log(navigator.languages);
console.log(navigator.onLine);
console.log("geolocation" in navigator);
~~~

`navigator.onLine` is only a connectivity hint. It does not prove that a particular server is reachable. `navigator.userAgent` is not a reliable way to identify a browser or operating system. Properties such as `appName`, `appVersion`, `product`, and `platform` are deprecated or unreliable.

## Detect a capability

~~~js
if ("geolocation" in navigator) {
    console.log("Location access can be requested.");
} else {
    console.log("Location is unavailable in this browser.");
}
~~~

Feature detection answers whether a capability exists. It does not replace handling denied permission, runtime errors, or unsupported contexts.

## Exercises with answers

1. **What does `navigator.language` usually provide?** The browser's preferred language tag.
2. **Does `navigator.onLine === true` guarantee a server can be reached?** No, it is only a browser connectivity hint.
3. **What is better than parsing `userAgent` to choose an API path?** Test for the API capability directly.

### Coding challenge with solution

Show the preferred browser language and whether geolocation is present.

~~~html
<p id="capability-report"></p>
~~~

~~~js
const capabilityReport = document.querySelector("#capability-report");
const language = navigator.language || "unknown";
const locationSupport = "geolocation" in navigator ? "available" : "unavailable";
capabilityReport.textContent = `Language: ${language}. Location API: ${locationSupport}.`;
~~~

| Previous | Next |
| --- | --- |
| [Work with Browser Session History](160-work-with-browser-session-history.md) | [Use Browser Dialogs Carefully](162-use-browser-dialogs-carefully.md) |
## References

- [Navigator](https://developer.mozilla.org/en-US/docs/Web/API/Navigator)
