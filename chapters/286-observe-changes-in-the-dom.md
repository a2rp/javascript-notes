| [Previous: Communicate with WebSockets and Server-Sent Events](285-communicate-with-websockets-and-server-sent-events.md) | [Next: Build a Service Worker](287-build-a-service-worker.md) |
| --- | ---: |

# 286 - Observe Changes in the DOM

**Course section:** Browser communication and platform APIs  
**Prerequisites:** DOM elements, callbacks, and events.  
**Core idea:** Browser observers report selected DOM changes, visibility changes, or element size changes without repeatedly checking them in a loop.

## Watch DOM mutations

Use `MutationObserver` when code needs to respond to nodes or attributes changing. Choose only the mutation types the feature needs.

~~~html
<ul id="task-list"><li>Read the observer notes</li></ul>
~~~

~~~js
const list = document.querySelector("#task-list");

const mutationObserver = new MutationObserver((records) => {
    for (const record of records) {
        console.log(record.type, record.addedNodes.length);
    }
});

mutationObserver.observe(list, {
    childList: true,
    subtree: true,
});

list.insertAdjacentHTML("beforeend", "<li>Try a new task</li>");
~~~

`childList` watches direct child additions or removals. `subtree` extends the watch to descendants. Other useful options include `attributes` and `characterData`. At least one of `childList`, `attributes`, or `characterData` must be enabled.

## Stop observing mutations

Call `disconnect()` when the work is complete. Any queued records not yet delivered are discarded. Call `takeRecords()` first if the pending records matter.

~~~js
const pendingRecords = mutationObserver.takeRecords();
console.log("Pending changes:", pendingRecords.length);
mutationObserver.disconnect();
~~~

Avoid changing the same observed property in a way that causes an endless callback loop. Filter records to the exact changes that matter and disconnect observers when their component or page is removed.

## Detect when an element enters view

Use `IntersectionObserver` for tasks such as starting an animation when a section appears, lazy-loading content, or detecting a list sentinel. It can observe several targets with one callback.

~~~js
const cards = document.querySelectorAll(".story-card");

const visibilityObserver = new IntersectionObserver((entries, observer) => {
    for (const entry of entries) {
        if (entry.isIntersecting) {
            entry.target.classList.add("is-visible");
            observer.unobserve(entry.target);
        }
    }
}, {
    root: null,
    threshold: 0.2,
});

cards.forEach((card) => visibilityObserver.observe(card));
~~~

`root: null` uses the viewport. A threshold of `0.2` means the callback can run when the target crosses the configured 20 percent visibility point. The callback also runs for the initial observation, including when an element is not intersecting yet.

For a scrollable panel, pass that panel as `root`. Use `disconnect()` to stop watching every target, or `unobserve(target)` to stop watching just one.

~~~js
visibilityObserver.disconnect();
~~~

## Respond to element size changes

`ResizeObserver` reports an element's content or border-box size. It helps when a component's layout depends on its own container size rather than the whole window.

~~~js
const panel = document.querySelector(".dashboard-panel");

const sizeObserver = new ResizeObserver((entries) => {
    for (const entry of entries) {
        const { width, height } = entry.contentRect;
        entry.target.dataset.layout = width < 480 ? "compact" : "wide";
        console.log(`Panel: ${width} by ${height}`);
    }
});

sizeObserver.observe(panel);
~~~

Stop observing with `sizeObserver.unobserve(panel)` or `sizeObserver.disconnect()`. If the callback changes the observed element's dimensions, it may trigger another resize notification. Keep the update stable and avoid repeatedly changing the same dimensions in response to each callback.

## Choose the right observer

| Observer | It reports | Example use |
| --- | --- | --- |
| `MutationObserver` | Selected changes to nodes, text, and attributes | Integrating with DOM managed by another script |
| `IntersectionObserver` | A target crossing visibility thresholds | Lazy loading or a scrolling sentinel |
| `ResizeObserver` | An element's content or border-box size changing | Adapting a component to its container |

Observers are notifications, not general replacements for direct code. If your own code already knows when it changed the DOM, call the needed function directly instead of watching for your own change.

## Solved review

1. **Which observer watches child or attribute changes?** `MutationObserver`.
2. **Which observer can detect when a card enters the viewport?** `IntersectionObserver`.
3. **Which observer reports an element's dimensions changing?** `ResizeObserver`.
4. **How can all targets be removed from an observer?** Call its `disconnect()` method.

## Solved exercise

Observe a container for newly added direct children and report the count:

~~~js
const container = document.querySelector("#results");

const resultObserver = new MutationObserver((records) => {
    const addedCount = records.reduce(
        (total, record) => total + record.addedNodes.length,
        0,
    );

    console.log(`${addedCount} node(s) added`);
});

resultObserver.observe(container, { childList: true });
~~~

The observer watches direct children because `subtree` is not enabled.

## Solved coding challenge

Add a `loaded` class when an image enters view, then stop watching that image:

~~~js
const imageObserver = new IntersectionObserver((entries, observer) => {
    for (const entry of entries) {
        if (entry.isIntersecting) {
            entry.target.src = entry.target.dataset.lazy;
            delete entry.target.dataset.lazy;
            entry.target.classList.add("loaded");
            observer.unobserve(entry.target);
        }
    }
}, { rootMargin: "100px" });

document.querySelectorAll("img[data-lazy]").forEach((image) => {
    imageObserver.observe(image);
});
~~~

The positive root margin lets the callback run shortly before an image reaches the visible viewport. Each image can start with a `data-lazy` attribute containing its image URL.

| [Previous: Communicate with WebSockets and Server-Sent Events](285-communicate-with-websockets-and-server-sent-events.md) | [Next: Build a Service Worker](287-build-a-service-worker.md) |
| --- | ---: |
## References

- [MutationObserver](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver)
