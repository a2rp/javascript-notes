# Chapter 155 - Add JavaScript-Powered Features

| Previous | Next |
| --- | --- |
| [Enhance Progressively with JavaScript](154-enhance-progressively-with-javascript.md) | [Style the Enhanced Page with CSS](156-style-the-enhanced-page-with-css.md) |

Use JavaScript for features that need changing data, interaction, or browser APIs. Keep content in the DOM, attach behavior with listeners, and provide useful status updates.

## Build a filter enhancement

An input can filter a list as the user types. The HTML list is still meaningful content even before the filter script runs.

~~~html
<label for="filter">Filter topics</label>
<input id="filter" type="search">
<ul id="topics">
    <li>Variables</li>
    <li>Functions</li>
    <li>Events</li>
</ul>
<p id="result-count" aria-live="polite"></p>
~~~

~~~js
const filter = document.querySelector("#filter");
const topicItems = [...document.querySelectorAll("#topics li")];
const resultCount = document.querySelector("#result-count");

filter.addEventListener("input", () => {
    const query = filter.value.trim().toLowerCase();
    let visibleCount = 0;

    for (const item of topicItems) {
        const isMatch = item.textContent.toLowerCase().includes(query);
        item.hidden = !isMatch;
        if (isMatch) visibleCount += 1;
    }

    resultCount.textContent = `${visibleCount} topic(s) shown.`;
});
~~~

Avoid using a feature just because it is possible. It should solve a real user need, communicate updates clearly, and handle empty or error states.

## Exercises with answers

1. **Which event suits a live filter field?** `input`.
2. **How can a script hide a non-matching list item?** Set its `hidden` property to `true`.
3. **Why provide an `aria-live` status?** It can announce changing result information to assistive technology.

### Coding challenge with solution

Add a live word count to a message field and show a clear limit.

~~~html
<label for="draft">Draft message</label>
<textarea id="draft" maxlength="200"></textarea>
<p id="word-count" aria-live="polite">0 words, 200 characters left</p>
~~~

~~~js
const draft = document.querySelector("#draft");
const wordCount = document.querySelector("#word-count");

draft.addEventListener("input", () => {
    const words = draft.value.trim().split(/\s+/).filter(Boolean);
    const remaining = 200 - draft.value.length;
    wordCount.textContent = `${words.length} words, ${remaining} characters left`;
});
~~~

| Previous | Next |
| --- | --- |
| [Enhance Progressively with JavaScript](154-enhance-progressively-with-javascript.md) | [Style the Enhanced Page with CSS](156-style-the-enhanced-page-with-css.md) |
## References

- [JavaScript first steps](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting)
