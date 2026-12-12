| [Previous: Retrieve Database Data through an Endpoint](268-retrieve-database-data-through-an-endpoint.md) | [Next: Build Small AJAX Examples](270-build-small-ajax-examples.md) |
| --- | ---: |

# 269 - Explore AJAX Applications

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapters 261 to 268.  
**Core idea:** Background requests are useful when a page needs fresh server data without replacing the whole document.

## Common interactions

- Search suggestions as a person types.
- Load more results after a button click.
- Refresh a notification count.
- Submit a form and show a result inline.
- Update a dashboard when the user changes a filter.

These patterns still need clear loading, success, empty, and error states.

## Use a button to load more

~~~js
const button = document.querySelector("#load-more");
const list = document.querySelector("#results");
let page = 1;

button.addEventListener("click", async () => {
    button.disabled = true;
    try {
        const response = await fetch(`/api/results?page=${page}`);
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const rows = await response.json();
        rows.forEach((row) => {
            const item = document.createElement("li");
            item.textContent = row.label;
            list.append(item);
        });
        page += 1;
    } catch {
        document.querySelector("#message").textContent = "More results could not be loaded.";
    } finally {
        button.disabled = false;
    }
});
~~~

Disable repeated actions while a request is pending when duplicate requests would be confusing.

## Make requests thoughtfully

Avoid sending a request on every keystroke without a plan. Debounce rapid input, cancel stale requests when appropriate, and avoid exposing private data in URLs or browser code.

## Solved review

1. **Name two useful AJAX application patterns.** Inline form submission and loading more results.
2. **Why show loading and error states?** They tell users what is happening and how the interaction ended.
3. **What can prevent excessive search requests?** Debouncing and canceling obsolete requests.

## Solved exercise

Disable a refresh button while its request is in progress:

~~~js
refreshButton.disabled = true;
try {
    await refreshData();
} finally {
    refreshButton.disabled = false;
}
~~~

The `finally` block restores the button after either success or failure.

## Solved coding challenge

Show a notification count from an endpoint:

~~~js
async function refreshCount() {
    const badge = document.querySelector("#notification-count");
    badge.textContent = "...";
    try {
        const response = await fetch("/api/notifications/count");
        if (!response.ok) throw new Error("Request failed");
        const data = await response.json();
        badge.textContent = String(data.count);
    } catch {
        badge.textContent = "?";
    }
}
~~~

The badge shows the returned count or a clear fallback marker.

| [Previous: Retrieve Database Data through an Endpoint](268-retrieve-database-data-through-an-endpoint.md) | [Next: Build Small AJAX Examples](270-build-small-ajax-examples.md) |
| --- | ---: |
## References

- [AJAX guide](https://developer.mozilla.org/en-US/docs/Web/Guide/AJAX)
