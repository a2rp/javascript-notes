| [Previous: Explore AJAX Applications](269-explore-ajax-applications.md) | [Next: Select Elements with jQuery](271-select-elements-with-jquery.md) |
| --- | ---: |

# 270 - Build Small AJAX Examples

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapters 261 to 269.  
**Core idea:** A useful request example includes an event, a request, response checks, a safe page update, and a failure path.

## Example: load a greeting

~~~js
document.querySelector("#load-greeting").addEventListener("click", async () => {
    const output = document.querySelector("#greeting");
    output.textContent = "Loading...";

    try {
        const response = await fetch("/api/greeting");
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const data = await response.json();
        output.textContent = data.greeting;
    } catch {
        output.textContent = "The greeting could not be loaded.";
    }
});
~~~

## Example: submit a form

~~~js
document.querySelector("#contact-form").addEventListener("submit", async (event) => {
    event.preventDefault();
    const form = event.currentTarget;
    const output = document.querySelector("#form-status");

    try {
        const response = await fetch("/api/contact", {
            method: "POST",
            body: new FormData(form),
        });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        output.textContent = "Your message was received.";
        form.reset();
    } catch {
        output.textContent = "Your message could not be sent.";
    }
});
~~~

The server must still validate the submitted fields and protect actions that require authentication.

## Choose Fetch or XHR

Use Fetch in most new browser code. Learn XHR to maintain older applications and understand examples that rely on `open`, `send`, `readyState`, and `responseText`.

## Solved review

1. **What should happen before submitting a form with Fetch?** Prevent the normal page navigation if the interaction is intended to stay on the page.
2. **Is a 404 a network error?** No, it is an HTTP response that must be checked through the status.
3. **Which browser API is common for new requests?** Fetch.

## Solved exercise

Build a GET URL with a user-entered category:

~~~js
const category = document.querySelector("#category").value;
const url = `/api/products?category=${encodeURIComponent(category)}`;
~~~

Encoding protects special characters in the query value.

## Solved coding challenge

Load a list, render safe list items, and show an empty state:

~~~js
async function loadProducts() {
    const list = document.querySelector("#products");
    list.replaceChildren();
    try {
        const response = await fetch("/api/products");
        if (!response.ok) throw new Error("Request failed");
        const products = await response.json();
        if (products.length === 0) {
            list.textContent = "No products are available.";
            return;
        }
        products.forEach(({ name }) => {
            const item = document.createElement("li");
            item.textContent = name;
            list.append(item);
        });
    } catch {
        list.textContent = "Products could not be loaded.";
    }
}
~~~

The code covers success, empty results, and failure without inserting untrusted HTML.

| [Previous: Explore AJAX Applications](269-explore-ajax-applications.md) | [Next: Select Elements with jQuery](271-select-elements-with-jquery.md) |
| --- | ---: |
## References

- [Using Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
