# Chapter 173 - Understand Web APIs

| Previous | Next |
| --- | --- |
| [Compare JSON and XML](172-compare-json-and-xml.md) | [Request a Location with Geolocation](174-request-a-location-with-geolocation.md) |

An API is a set of rules and tools that lets one piece of software use another. Browser Web APIs give JavaScript access to features such as the DOM, network requests, storage, location, and background workers.

## Browser API and service API

- A browser API is provided by the browser, such as `document.querySelector()` or `navigator.geolocation`.
- A web service API is provided by a server and accessed over a network, often using Fetch.
- A third-party API is provided by another organization and may require permission, an account, or an API key.

~~~js
const heading = document.querySelector("h1"); // DOM API
const response = await fetch("/api/lessons"); // Network request to a service
~~~

## Check support and handle failure

APIs can be unavailable, permission-gated, or fail at runtime. Test for the capability you need and handle rejected operations.

~~~js
if ("geolocation" in navigator) {
    console.log("This browser exposes the location API.");
} else {
    console.log("Location is not available here.");
}
~~~

An API being present does not mean the user has granted permission or that a server request will succeed. Explain sensitive requests and provide a useful alternative.

## Exercises with answers

1. **What is an API?** A defined interface for one piece of software to use another.
2. **Is `document` a browser API?** Yes, it is part of the DOM API.
3. **Does API support guarantee an operation will succeed?** No, permissions, network conditions, and runtime errors still matter.

### Coding challenge with solution

Check whether the browser exposes geolocation and show a friendly message.

~~~js
const apiStatus = document.querySelector("#api-status");

apiStatus.textContent = "geolocation" in navigator
    ? "Location can be requested when you choose."
    : "Location is not available in this browser.";
~~~

| Previous | Next |
| --- | --- |
| [Compare JSON and XML](172-compare-json-and-xml.md) | [Request a Location with Geolocation](174-request-a-location-with-geolocation.md) |
## References

- [Web APIs](https://developer.mozilla.org/en-US/docs/Web/API)
