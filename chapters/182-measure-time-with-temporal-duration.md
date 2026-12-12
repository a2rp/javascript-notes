# Chapter 182 - Measure Time with Temporal Duration

| Previous | Next |
| --- | --- |
| [Compare Temporal with Date](181-compare-temporal-with-date.md) | [Represent Exact Time with Temporal Instant](183-represent-exact-time-with-temporal-instant.md) |

`Temporal.Duration` represents a length of time in years, months, weeks, days, hours, minutes, seconds, milliseconds, microseconds, and nanoseconds. A duration is not a date and does not point to a moment.

## Create durations

~~~js
const breakLength = Temporal.Duration.from({ minutes: 15 });
const classLength = Temporal.Duration.from({ hours: 1, minutes: 20 });
const fromText = Temporal.Duration.from("P2DT3H");

console.log(classLength.toString()); // PT1H20M
~~~

In an ISO duration string, `P` begins the date portion and `T` begins the time portion. For example, `P2DT3H` means two days and three hours.

## Get a numeric total

~~~js
const work = Temporal.Duration.from({ hours: 2, minutes: 30 });
console.log(work.total({ unit: "minutes" })); // 150
~~~

Converting years or months to days requires a reference date because months and years have different lengths. Use `relativeTo` when converting calendar units.

~~~js
const month = Temporal.Duration.from({ months: 1 });
console.log(month.total({ unit: "days", relativeTo: "2026-02-01" })); // 28
~~~

## Exercises with answers

1. **What does a duration represent?** An amount of elapsed or calendar time.
2. **What ISO duration does `P2DT3H` represent?** Two days and three hours.
3. **Why does totaling a month as days need a reference date?** The number of days in a month depends on which month and year it refers to.

### Coding challenge with solution

Create a 95 minute lesson duration and show it as minutes and a formatted string.

~~~js
const lesson = Temporal.Duration.from({ hours: 1, minutes: 35 });
console.log(`${lesson.total({ unit: "minutes" })} minutes`);
console.log(lesson.toString());
~~~

| Previous | Next |
| --- | --- |
| [Compare Temporal with Date](181-compare-temporal-with-date.md) | [Represent Exact Time with Temporal Instant](183-represent-exact-time-with-temporal-instant.md) |
## References

- [Temporal.Duration](https://tc39.es/proposal-temporal/docs/duration.html)
