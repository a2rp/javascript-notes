| [Previous: Build a Service Worker](287-build-a-service-worker.md) | [All chapter files](./) |
| --- | ---: |

# 288 - Manage JavaScript Memory

**Course section:** Browser communication and platform APIs  
**Prerequisites:** Objects, functions, events, maps, and browser APIs.  
**Core idea:** JavaScript reclaims unreachable memory automatically, but code must release references and ongoing work that are no longer needed.

## Understand reachability

JavaScript engines allocate memory for values and later reclaim objects that can no longer be reached by running code. A value can remain reachable through a variable, an object property, a closure, a timer, or a registered event listener.

~~~js
let selectedUser = { name: "Mina" };

selectedUser = null;
~~~

After the assignment, this variable no longer keeps the original object reachable. If some other live object still refers to it, the object can still be needed. The garbage collector decides when to reclaim unreachable memory. JavaScript does not provide a standard command to force collection.

## Remove long-lived references

A memory leak can happen when code keeps references to data that the application no longer needs. A global array that grows forever is one simple example:

~~~js
const visitedPages = [];

function recordPage(path) {
    visitedPages.push({ path, visitedAt: Date.now() });
}
~~~

If the page only needs the most recent 100 visits, limit the collection:

~~~js
function recordRecentPage(path) {
    visitedPages.push({ path, visitedAt: Date.now() });

    if (visitedPages.length > 100) {
        visitedPages.shift();
    }
}
~~~

Deleting a reference or bounding a collection is more reliable than expecting garbage collection to understand when a program's data is no longer useful.

## Clean up event listeners and timers

Long-lived event targets and timers can keep callbacks and the values they close over reachable. Remove listeners and stop timers when their feature ends.

~~~js
function watchWindowSize(onChange) {
    const handleResize = () => onChange(window.innerWidth);
    window.addEventListener("resize", handleResize);

    const timerId = setInterval(() => {
        console.log("Still watching the window");
    }, 10000);

    return () => {
        window.removeEventListener("resize", handleResize);
        clearInterval(timerId);
    };
}

const stopWatching = watchWindowSize(console.log);
// Call stopWatching() when the feature is removed.
~~~

For groups of event listeners, an `AbortController` can make cleanup easier:

~~~js
const controller = new AbortController();

window.addEventListener("resize", updateLayout, {
    signal: controller.signal,
});

document.addEventListener("visibilitychange", updateVisibility, {
    signal: controller.signal,
});

// Remove listeners registered with this signal.
controller.abort();
~~~

Also disconnect observers, close network connections, and release other resources when a feature ends. Those cleanup actions prevent unnecessary work and can release related references.

## Use WeakMap for object-associated metadata

A regular `Map` strongly retains its keys until they are removed. A `WeakMap` is useful when metadata should share the lifetime of an object key and the map does not need to be iterated.

~~~js
const privateDetails = new WeakMap();

function attachDetails(element, details) {
    privateDetails.set(element, details);
}

function getDetails(element) {
    return privateDetails.get(element);
}
~~~

When code no longer has a reference to the element, the `WeakMap` itself does not keep that key alive. A `WeakMap` cannot be enumerated, because its keys may disappear as garbage collection occurs.

## Treat WeakRef and finalizers as advanced tools

`WeakRef` allows code to hold a reference that does not keep its target alive. Its `deref()` method can return `undefined`, so the target must be checked each time:

~~~js
const optionalReference = new WeakRef({ label: "temporary" });
const value = optionalReference.deref();

if (value) {
    console.log(value.label);
}
~~~

Do not use `WeakRef` to store data the program must always have. Avoid depending on garbage collection timing. `FinalizationRegistry` callbacks may run much later than expected or may not run before the program exits, so they must not perform essential application logic.

## Find and fix memory growth

When a page's memory usage keeps increasing, first reproduce the same user flow more than once. Look for unbounded arrays, maps, listeners, timers, observers, detached DOM nodes that remain referenced, and connections that are not closed. Browser developer tools can record heap snapshots and compare retained objects between runs.

Prefer explicit lifecycle cleanup and bounded data structures. Do not add `WeakRef` as a substitute for finding and removing an unnecessary strong reference.

## Solved review

1. **When can an object be collected?** When it is no longer reachable from live program references, subject to the engine's garbage collection process.
2. **Can ordinary JavaScript force garbage collection?** No standard JavaScript API guarantees a forced collection.
3. **Why can an event listener retain data?** Its callback may close over values, and a long-lived event target can keep that callback reachable.
4. **When is `WeakMap` useful?** When metadata should be associated with object keys without the map itself keeping those keys alive or needing enumeration.

## Solved exercise

Keep at most three recent search terms:

~~~js
const recentSearches = [];

function rememberSearch(term) {
    recentSearches.push(term);

    while (recentSearches.length > 3) {
        recentSearches.shift();
    }
}
~~~

The array has a fixed upper bound, so previous terms do not accumulate forever.

## Solved coding challenge

Register a listener and return a cleanup function that removes it:

~~~js
function observeButton(button, onClick) {
    const handleClick = () => onClick(button.dataset.action);
    button.addEventListener("click", handleClick);

    return function cleanup() {
        button.removeEventListener("click", handleClick);
    };
}

const stopObserving = observeButton(
    document.querySelector("button"),
    (action) => console.log(action),
);

// Call this when the button feature is removed.
stopObserving();
~~~

The same callback reference is used for registration and removal, so the listener can be removed and its closure can become eligible for collection when no other references remain.

| [Previous: Build a Service Worker](287-build-a-service-worker.md) | [All chapter files](./) |
| --- | ---: |
## References

- [Memory management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_management)
