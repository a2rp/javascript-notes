# Chapter 190 - Read the Current Time with Temporal.Now

| Previous | Next |
| --- | --- |
| [Work with Time Zones](189-work-with-time-zones.md) | [Add and Subtract Temporal Values](191-add-and-subtract-temporal-values.md) |

`Temporal.Now` provides the current instant and values in the system's current time zone. The current time changes each time it is read, so store a value when several calculations must use the same starting point.

## Current instant and local values

~~~js
const instantNow = Temporal.Now.instant();
const zonedNow = Temporal.Now.zonedDateTimeISO();
const dateNow = Temporal.Now.plainDateISO();
const timeNow = Temporal.Now.plainTimeISO();

console.log(instantNow.toString());
console.log(zonedNow.toString());
console.log(dateNow.toString());
console.log(timeNow.toString());
~~~

The ISO methods explicitly use the ISO calendar. `Temporal.Now.timeZoneId()` reports the environment's current time-zone identifier. For a business event, specify the intended zone instead of assuming the user's system zone.

~~~js
const nowInTokyo = Temporal.Now.zonedDateTimeISO("Asia/Tokyo");
console.log(nowInTokyo.toString());
~~~

## Measure elapsed time

~~~js
const start = Temporal.Now.instant();
// Run a task here.
const finish = Temporal.Now.instant();
const elapsed = start.until(finish);
console.log(elapsed.total({ unit: "milliseconds" }));
~~~

For measuring high-resolution duration of program execution, a monotonic performance clock such as `performance.now()` is often more appropriate than wall-clock time.

## Exercises with answers

1. **Which method returns the current exact instant?** `Temporal.Now.instant()`.
2. **Which method returns a current date in the system zone?** `Temporal.Now.plainDateISO()` returns the current ISO date; `Temporal.Now.zonedDateTimeISO()` includes the zone.
3. **What is a better clock for benchmarking elapsed code time?** A monotonic clock such as `performance.now()`.

### Coding challenge with solution

Capture the current instant once and show its local time in a chosen zone.

~~~js
const capturedNow = Temporal.Now.instant();
const localNow = capturedNow.toZonedDateTimeISO("Asia/Kolkata");
console.log(`Exact: ${capturedNow.toString()}`);
console.log(`Kolkata: ${localNow.toString()}`);
~~~

| Previous | Next |
| --- | --- |
| [Work with Time Zones](189-work-with-time-zones.md) | [Add and Subtract Temporal Values](191-add-and-subtract-temporal-values.md) |
## References

- [Temporal.Now](https://tc39.es/proposal-temporal/docs/now.html)
