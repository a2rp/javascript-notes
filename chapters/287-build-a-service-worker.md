| [Previous: Observe Changes in the DOM](286-observe-changes-in-the-dom.md) | [Next: Manage JavaScript Memory](288-manage-javascript-memory.md) |
| --- | ---: |

# 287 - Build a Service Worker

**Course section:** Browser communication and platform APIs  
**Prerequisites:** Promises, fetch, events, and browser storage.  
**Core idea:** A service worker is a background script that can intercept requests and use the Cache API to help a site work during network interruptions.

## Understand the service worker

A service worker runs separately from a page and does not have access to the DOM. The browser can stop it when it is idle and start it again for an event, so store durable data in browser storage rather than relying on global variables remaining in memory.

Service workers require a secure context, usually HTTPS. Browsers allow `localhost` for local development. A worker's script location also sets the scope it can control, so place and register it carefully.

## Register a worker from the page

Register the script after the page loads. Check support and handle registration failures.

~~~js
if ("serviceWorker" in navigator) {
    window.addEventListener("load", async () => {
        try {
            const registration = await navigator.serviceWorker.register(
                "/service-worker.js",
            );
            console.log("Service worker scope:", registration.scope);
        } catch (error) {
            console.error("Service worker registration failed", error);
        }
    });
}
~~~

The path `/service-worker.js` is rooted at the website origin. A worker under a subdirectory normally controls only that directory and its descendants unless the server allows a broader scope.

## Install and cache essential files

The `install` event is a place to prepare the first cache. `event.waitUntil()` keeps the installation event pending until its promise finishes. If adding required assets fails, installation can fail instead of activating a worker without those files.

~~~js
const CACHE_NAME = "field-notes-v1";
const APP_FILES = ["/", "/index.html", "/offline.html"];

self.addEventListener("install", (event) => {
    event.waitUntil(
        caches.open(CACHE_NAME).then((cache) => cache.addAll(APP_FILES)),
    );
});
~~~

`self` refers to the service worker global scope. Cache only assets that are safe and useful to serve offline. Do not put private, user-specific responses into a shared cache without a deliberate privacy and invalidation design.

## Remove old caches during activation

When a new worker activates, delete caches owned by this application that have an older version. Leave unrelated cache names alone.

~~~js
self.addEventListener("activate", (event) => {
    const currentCaches = new Set([CACHE_NAME]);

    event.waitUntil(
        caches.keys().then((cacheNames) => Promise.all(
            cacheNames
                .filter((name) => name.startsWith("field-notes-") && !currentCaches.has(name))
                .map((name) => caches.delete(name)),
        )),
    );
});
~~~

An updated worker may wait until existing pages using the old worker are closed. This gives the current pages time to finish with one consistent version. Methods such as `skipWaiting()` and `clients.claim()` can change this lifecycle, but use them only when the update behavior has been considered for the whole application.

## Intercept requests with a cache-first strategy

The `fetch` event lets a worker respond to requests from controlled pages. This example uses a cache-first strategy for same-origin `GET` requests and falls back to the network for anything not cached.

~~~js
self.addEventListener("fetch", (event) => {
    const request = event.request;
    const requestUrl = new URL(request.url);

    if (request.method !== "GET" || requestUrl.origin !== self.location.origin) {
        return;
    }

    event.respondWith(
        caches.match(request).then((cachedResponse) => {
            return cachedResponse || fetch(request);
        }),
    );
});
~~~

`event.respondWith()` must be called synchronously while handling the fetch event. A cache-first strategy can return old content until the cache changes, so it is most useful for versioned or stable assets. A network-first strategy may be a better fit for frequently changing pages or data.

## Return a fallback page for offline navigation

For navigation requests, try the network first and use a cached offline page if the network request fails:

~~~js
self.addEventListener("fetch", (event) => {
    if (event.request.mode !== "navigate") {
        return;
    }

    event.respondWith(
        fetch(event.request).catch(async () => {
            const cache = await caches.open(CACHE_NAME);
            return cache.match("/offline.html");
        }),
    );
});
~~~

In a complete worker, combine request handling into a single `fetch` listener and choose the correct strategy for each request. The shorter examples show separate ideas and should be merged before copying into one file.

## Test and update a service worker

Test the site on `localhost` or HTTPS. Use the browser's developer tools to inspect registration, lifecycle state, cache contents, and offline behavior. A cached response can hide an updated file, so change the cache version when required assets change and remove only the old caches owned by your application.

## Solved review

1. **Can a service worker read or change the page DOM?** No. It runs outside the page's DOM environment.
2. **Which event is commonly used to pre-cache required files?** `install`.
3. **Which event can intercept a request from a controlled page?** `fetch`.
4. **What should a service worker use for durable data instead of a global variable?** A persistent browser storage API such as Cache Storage or IndexedDB, selected for the data's purpose.

## Solved exercise

Cache a page and an offline fallback during installation:

~~~js
const cacheName = "reading-room-v1";

self.addEventListener("install", (event) => {
    event.waitUntil(
        caches.open(cacheName).then((cache) => {
            return cache.addAll(["/", "/offline.html"]);
        }),
    );
});
~~~

The install event waits for both files to be added. If either required file cannot be cached, the installation promise rejects.

## Solved coding challenge

Delete only previous cache versions with this app's prefix:

~~~js
const activeCache = "reading-room-v2";

self.addEventListener("activate", (event) => {
    event.waitUntil(
        caches.keys().then((names) => Promise.all(
            names
                .filter((name) => name.startsWith("reading-room-") && name !== activeCache)
                .map((name) => caches.delete(name)),
        )),
    );
});
~~~

The prefix check prevents this worker from deleting caches that belong to another application or feature.

| [Previous: Observe Changes in the DOM](286-observe-changes-in-the-dom.md) | [Next: Manage JavaScript Memory](288-manage-javascript-memory.md) |
| --- | ---: |
## References

- [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
