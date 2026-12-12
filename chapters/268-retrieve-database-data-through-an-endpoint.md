| [Previous: Connect Browser Requests to ASP](267-connect-browser-requests-to-asp.md) | [Next: Explore AJAX Applications](269-explore-ajax-applications.md) |
| --- | ---: |

# 268 - Retrieve Database Data through an Endpoint

**Course section:** Web requests and legacy browser tools  
**Prerequisites:** Chapters 261 to 267 and basic database concepts.  
**Core idea:** Browser code asks an application endpoint for data; trusted server code checks access and queries the database.

## Keep the database behind the server

~~~text
Browser -> HTTP endpoint -> server validation and authorization -> database
Browser <- JSON response <- server serialization <- database result
~~~

The browser should not connect directly to a private database. Database credentials and query logic belong in the server environment.

## Send a search query

~~~js
const params = new URLSearchParams({ q: "accessibility" });
const response = await fetch(`/api/articles?${params}`);
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const articles = await response.json();
~~~

The server validates the search term, applies access rules, uses a parameterized query, and returns only permitted fields.

## Render result rows safely

~~~js
const list = document.querySelector("#articles");
list.replaceChildren();

for (const article of articles) {
    const item = document.createElement("li");
    item.textContent = article.title;
    list.append(item);
}
~~~

Using `textContent` avoids treating database text as executable markup. A database value is not automatically trusted just because it came from your own server.

## Solved review

1. **Where should database credentials be stored?** In the protected server environment.
2. **How can server code prevent query injection?** Use parameterized queries and validate inputs.
3. **Why use `textContent` for a returned title?** It displays the title as text rather than parsing it as HTML.

## Solved exercise

Build an encoded search URL:

~~~js
const query = "books & notes";
const url = `/api/search?q=${encodeURIComponent(query)}`;
console.log(url);
~~~

Encoding preserves special characters as a single query value.

## Solved coding challenge

Create a search function with empty-state and error handling:

~~~js
async function searchArticles(query) {
    const output = document.querySelector("#results");
    output.textContent = "Searching...";

    try {
        const url = `/api/articles?q=${encodeURIComponent(query)}`;
        const response = await fetch(url);
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const articles = await response.json();
        output.textContent = articles.length
            ? articles.map((article) => article.title).join(", ")
            : "No matching articles.";
    } catch {
        output.textContent = "Search is unavailable.";
    }
}
~~~

The function handles loading, success, empty results, and request failure.

| [Previous: Connect Browser Requests to ASP](267-connect-browser-requests-to-asp.md) | [Next: Explore AJAX Applications](269-explore-ajax-applications.md) |
| --- | ---: |
## References

- [ASP.NET Core Web API and data](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api)
