| [Previous: Work with npm Packages](281-work-with-npm-packages.md) | [Next: Use Testing and Code Quality Tools](283-use-testing-and-code-quality-tools.md) |
| --- | ---: |

# 282 - Test JavaScript Functions

**Course section:** Modern JavaScript and runtime tools  
**Prerequisites:** Chapters 280 and 281, plus functions, modules, and errors.  
**Core idea:** Automated tests check that code produces expected results for normal inputs, edge cases, and failures.

## Write a small function

~~~js
// math.js
export function clamp(value, minimum, maximum) {
    if (minimum > maximum) throw new RangeError("Minimum exceeds maximum");
    return Math.min(Math.max(value, minimum), maximum);
}
~~~

Small functions with clear inputs and outputs are easier to test than code tied directly to the page or network.

## Add a test with Node's built-in test runner

~~~js
// math.test.js
import test from "node:test";
import assert from "node:assert/strict";
import { clamp } from "./math.js";

test("clamp keeps a value inside the range", () => {
    assert.equal(clamp(5, 0, 10), 5);
    assert.equal(clamp(-3, 0, 10), 0);
    assert.equal(clamp(15, 0, 10), 10);
});

test("clamp rejects an invalid range", () => {
    assert.throws(() => clamp(5, 10, 0), RangeError);
});
~~~

Add a package script and run the tests:

~~~json
{
    "scripts": {
        "test": "node --test"
    }
}
~~~

~~~sh
npm test
~~~

Use strict assertions so unexpected type conversions do not accidentally pass.

## Test asynchronous behavior

~~~js
test("a promise resolves with a value", async () => {
    const value = await Promise.resolve("ready");
    assert.equal(value, "ready");
});
~~~

An async test should await the work it checks. Otherwise, the test runner may finish before the promise settles.

## Choose meaningful test cases

- A normal input.
- Boundary values such as zero or the minimum and maximum.
- Invalid input and expected errors.
- Asynchronous success and failure where relevant.

Avoid tests that only repeat the code's implementation line by line. Test observable behavior.

## Solved review

1. **What is an assertion?** A check that fails the test when an expected condition is false.
2. **Why test boundary values?** They often reveal errors that typical inputs do not expose.
3. **Why await asynchronous work in a test?** So the runner waits for and observes its result or failure.

## Solved exercise

Test that a function formats a title with whitespace trimmed:

~~~js
function formatTitle(value) {
    return value.trim();
}

test("formatTitle trims surrounding spaces", () => {
    assert.equal(formatTitle("  Notes  "), "Notes");
});
~~~

The test passes when the function returns `Notes`.

## Solved coding challenge

Test both successful and rejected asynchronous results:

~~~js
async function loadCount(load) {
    const result = await load();
    if (!Number.isInteger(result)) throw new TypeError("Count must be an integer");
    return result;
}

test("loadCount returns a valid integer", async () => {
    assert.equal(await loadCount(async () => 4), 4);
});

test("loadCount rejects invalid data", async () => {
    await assert.rejects(loadCount(async () => "four"), TypeError);
});
~~~

The tests cover a valid result and a rejected invalid result.

| [Previous: Work with npm Packages](281-work-with-npm-packages.md) | [Next: Use Testing and Code Quality Tools](283-use-testing-and-code-quality-tools.md) |
| --- | ---: |
## References

- [Node.js test runner](https://nodejs.org/api/test.html)
