# Chapter 125 - Improve JavaScript Performance Thoughtfully

| Previous | Next |
| --- | --- |
| [Avoid Common JavaScript Mistakes](124-avoid-common-javascript-mistakes.md) | [Find JavaScript Features in the Alphabetic Reference](126-find-javascript-features-in-the-alphabetic-reference.md) |

Performance work should start with evidence. Measure the behavior that feels slow, identify the part that takes time, and make a focused change. Clear code is usually the right starting point.

## Measure before optimizing

For a quick timing check, `performance.now()` gives a high-resolution timestamp in browsers.

~~~js
const start = performance.now();
const total = Array.from({ length: 10000 }, (_, index) => index)
    .reduce((sum, value) => sum + value, 0);
const elapsed = performance.now() - start;

console.log({ total, elapsedMilliseconds: elapsed });
~~~

One timing is not a reliable benchmark. Repeat measurements and use browser performance tools to understand real page behavior.

## Avoid repeated work

Calculate invariant values once when it improves clarity or measurably reduces work.

~~~js
const values = [4, 8, 12];
const limit = values.length;

for (let index = 0; index < limit; index += 1) {
    console.log(values[index]);
}
~~~

Modern JavaScript engines optimize many common loops. Do not make code harder to read for tiny theoretical gains.

## Reuse DOM references and batch updates

~~~js
const output = document.querySelector("#output");
output.textContent = "Processing complete";
output.classList.add("success");
~~~

Keep the DOM reasonably small and avoid repeatedly querying the same element inside a tight loop. When creating many elements, build them in memory and append them together when appropriate.

~~~js
const list = document.querySelector("#results");
const fragment = document.createDocumentFragment();

for (const name of ["Mina", "Dev", "Sol"]) {
    const item = document.createElement("li");
    item.textContent = name;
    fragment.append(item);
}

list.append(fragment);
~~~

## Load code without blocking page parsing

An external classic script with `defer` runs after HTML parsing and preserves order relative to other deferred scripts.

~~~html
<script src="app.js" defer></script>
~~~

Modules are deferred by default. Choose a loading strategy that fits the script's dependencies and when the page needs it.

## Avoid needless complexity

Create variables when they clarify a value or allow it to be reused. Avoid `with`, which makes name lookup confusing and is unavailable in strict mode. Prefer straightforward code, then profile before rewriting a working section.

## Exercises with answers

1. **What should you do before optimizing a slow feature?**

   Measure it and identify which part actually takes time.

2. **Why can batching many DOM insertions help?**

   It can reduce repeated updates to the live document while the items are assembled.

3. **What does `defer` do for an external classic script?**

   It lets HTML parsing continue and runs the script after parsing, while deferred scripts keep document order.

### Coding challenge with solution

Build a list of labels with one combined append, and measure how long the rendering portion takes.

~~~js
function renderLabels(labels, target) {
    const start = performance.now();
    const fragment = document.createDocumentFragment();

    for (const label of labels) {
        const item = document.createElement("li");
        item.textContent = label;
        fragment.append(item);
    }

    target.append(fragment);
    return performance.now() - start;
}

const elapsed = renderLabels(["Plan", "Build", "Review"], document.querySelector("#steps"));
console.log(`Rendered in ${elapsed.toFixed(2)} ms`);
~~~

| Previous | Next |
| --- | --- |
| [Avoid Common JavaScript Mistakes](124-avoid-common-javascript-mistakes.md) | [Find JavaScript Features in the Alphabetic Reference](126-find-javascript-features-in-the-alphabetic-reference.md) |
## References

- [JavaScript performance](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/JavaScript)
