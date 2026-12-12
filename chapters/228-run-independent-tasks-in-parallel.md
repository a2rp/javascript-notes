| [Previous: Write Promise-Based Functions with async](227-write-promise-based-functions-with-async.md) | [Next: Trace Work Through the Event Loop](229-trace-work-through-the-event-loop.md) |
| --- | ---: |

# 228 - Run Independent Tasks in Parallel

**Course section:** Asynchronous JavaScript  
**Prerequisites:** Chapters 088 to 092 and 226 to 227.  
**Core idea:** Start independent Promise operations before awaiting them together. Choose a Promise combinator based on what result or failure behavior the task needs.

## Wait for every operation

~~~js
const profilePromise = fetch("/api/profile");
const settingsPromise = fetch("/api/settings");

const [profileResponse, settingsResponse] = await Promise.all([
    profilePromise,
    settingsPromise,
]);
~~~

The requests start before `Promise.all` is awaited. Results keep the same order as the input list. `Promise.all` rejects as soon as one input rejects, but it does not automatically cancel the other operations.

## Choose a combinator

| Method | Settles when | Result |
| --- | --- | --- |
| `Promise.all` | All fulfill, or one rejects | Array of values, or first rejection |
| `Promise.allSettled` | Every input settles | Array of status records |
| `Promise.race` | First input settles | First fulfillment or rejection |
| `Promise.any` | First input fulfills, or all reject | First fulfilled value, or `AggregateError` |

~~~js
const statuses = await Promise.allSettled([
    Promise.resolve("saved"),
    Promise.reject(new Error("offline")),
]);
console.log(statuses.map((item) => item.status));
~~~

The output is `["fulfilled", "rejected"]`.

## Do not await independent tasks one by one

~~~js
const first = loadProfile();
const second = loadSettings();
const [profile, settings] = await Promise.all([first, second]);
~~~

Starting both operations first lets their waiting periods overlap. If the second task depends on the first result, sequence them instead.

## Solved review

1. **Which combinator waits for every outcome?** `Promise.allSettled`.
2. **Does `Promise.all` preserve input order in its values array?** Yes.
3. **Does `Promise.race` cancel the slower inputs?** No.
4. **When does `Promise.any` reject?** When every input rejects.

## Solved exercise

Combine two independent calculations:

~~~js
async function combineCalculations() {
    const [double, triple] = await Promise.all([
        Promise.resolve(5).then((value) => value * 2),
        Promise.resolve(5).then((value) => value * 3),
    ]);
    console.log(double + triple);
}

combineCalculations();
~~~

The result is `25`.

## Solved coding challenge

Return every task's fulfilled value and rejection message without failing the whole group:

~~~js
async function collectOutcomes(tasks) {
    const outcomes = await Promise.allSettled(tasks);
    return outcomes.map((outcome) => outcome.status === "fulfilled"
        ? outcome.value
        : outcome.reason.message);
}

collectOutcomes([Promise.resolve("A"), Promise.reject(new Error("B failed"))])
    .then(console.log);
~~~

The result is `["A", "B failed"]`.

| [Previous: Write Promise-Based Functions with async](227-write-promise-based-functions-with-async.md) | [Next: Trace Work Through the Event Loop](229-trace-work-through-the-event-loop.md) |
| --- | ---: |
## References

- [Promise.all()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)
