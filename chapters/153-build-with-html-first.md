# Chapter 153 - Build with HTML First

| Previous | Next |
| --- | --- |
| [Handle Events with addEventListener](152-handle-events-with-add-event-listener.md) | [Enhance Progressively with JavaScript](154-enhance-progressively-with-javascript.md) |

HTML-first development starts with useful content and native controls. CSS improves presentation, and JavaScript adds behavior when native browser features are not enough.

## Start with meaningful structure

Use headings, landmarks, links, buttons, and forms according to their purpose. This makes content understandable before visual styling or scripting.

~~~html
<main>
    <article>
        <h1>Field Notes</h1>
        <p>Observations from a weekend walk.</p>
        <a href="/entries">Browse all entries</a>
    </article>
</main>
~~~

Use an anchor to navigate and a button to perform an action. Prefer native HTML features before writing custom behavior.

~~~html
<details>
    <summary>Show the packing list</summary>
    <ul>
        <li>Water</li>
        <li>Notebook</li>
    </ul>
</details>

<form action="/subscribe" method="post">
    <label for="email">Email address</label>
    <input id="email" name="email" type="email" required>
    <button type="submit">Subscribe</button>
</form>
~~~

The disclosure works without JavaScript. The email input and `required` provide useful native form behavior. A server endpoint can process the form even if a script does not run.

## Add only necessary scripting

JavaScript is useful for updates that depend on state, custom workflows, or data already on the page. Start with semantic, functioning markup so the script enhances an actual interface.

## Exercises with answers

1. **Which element navigates to another page?** An `<a>` element with an `href`.
2. **Which element represents an action?** A `<button>`.
3. **Does `<details>` need JavaScript to open and close?** No, the browser provides this behavior.

### Coding challenge with solution

Create a small FAQ that is usable before any JavaScript is added.

~~~html
<main>
    <h1>Workshop FAQ</h1>
    <details>
        <summary>What should I bring?</summary>
        <p>Bring a notebook and a device for practice.</p>
    </details>
    <details>
        <summary>Do I need to register?</summary>
        <p>Yes. Use the registration form to reserve a place.</p>
    </details>
    <a href="/register">Go to registration</a>
</main>
~~~

| Previous | Next |
| --- | --- |
| [Handle Events with addEventListener](152-handle-events-with-add-event-listener.md) | [Enhance Progressively with JavaScript](154-enhance-progressively-with-javascript.md) |
## References

- [HTML basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
