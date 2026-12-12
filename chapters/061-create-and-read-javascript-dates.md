# Chapter 061 - Create and Read JavaScript Dates

| Previous | Next |
| --- | --- |
| [Use JavaScript Strict Mode](060-use-javascript-strict-mode.md) | [Choose Clear JavaScript Date Formats](062-choose-clear-javascript-date-formats.md) |

JavaScript's Date object represents a particular point in time. A Date can be created from the current clock, from a timestamp, or from a date string.

## Create the current date

~~~js
const now = new Date();
console.log(now);
~~~

The exact output depends on the computer's clock and timezone.

## Create a date from components

The multi-number constructor uses year, month index, day, hour, minute, second, and millisecond. Month indexes start at 0, so January is 0 and December is 11:

~~~js
const launch = new Date(2025, 6, 20, 9, 30);
console.log(launch.getFullYear()); // 2025
console.log(launch.getMonth()); // 6, July
console.log(launch.getDate()); // 20
~~~

Values can overflow into the next month or year. This can be useful for date arithmetic but confusing if the month index is wrong.

## Create a date from milliseconds

A timestamp counts milliseconds from the Unix epoch, 1970-01-01T00:00:00.000Z:

~~~js
const epochStart = new Date(0);
const oneSecondLater = new Date(1000);

console.log(epochStart.toISOString()); // 1970-01-01T00:00:00.000Z
console.log(oneSecondLater.getTime()); // 1000
~~~

Use Date.now() when only the current timestamp is needed:

~~~js
const startedAt = Date.now();
console.log(startedAt);
~~~

## Parse a standard date string

ISO-style strings with an explicit timezone are a reliable format for exchanging dates:

~~~js
const meeting = new Date("2025-07-20T09:30:00Z");
console.log(meeting.toISOString());
~~~

The Z marks UTC. Date-only strings are interpreted as UTC by JavaScript, while date-time strings without an offset can be treated as local time. Include an offset when the intended timezone matters.

## Compare dates with timestamps

~~~js
const first = new Date("2025-01-01T00:00:00Z");
const second = new Date("2025-01-02T00:00:00Z");

console.log(first.getTime() < second.getTime()); // true
~~~

## Common mistakes

- Month indexes in the multi-number constructor start at 0.
- A Date stores an instant, but display methods may use local timezone.
- Locale-dependent strings are ambiguous for parsing. Prefer ISO strings with an explicit timezone.
- Date.now returns a number, while new Date() returns a Date object.

## Exercises with solutions

### Exercise 1

Create a date for March 5, 2025 using the component constructor.

~~~js
const date = new Date(2025, 2, 5);
console.log(date.getMonth()); // 2
console.log(date.getDate()); // 5
~~~

### Exercise 2

Create the instant at the Unix epoch and print its timestamp.

~~~js
const epoch = new Date(0);
console.log(epoch.getTime()); // 0
~~~

### Exercise 3

Check which of two ISO instants comes first.

~~~js
const early = new Date("2025-03-01T10:00:00Z");
const late = new Date("2025-03-01T11:00:00Z");
console.log(early < late); // true
~~~

## Coding challenge - Calculate elapsed time

Find the whole number of seconds between two known timestamps:

~~~js
const start = new Date("2025-04-01T08:00:00Z");
const finish = new Date("2025-04-01T08:02:30Z");
const seconds = (finish.getTime() - start.getTime()) / 1000;
console.log(seconds); // 150
~~~

## Key takeaways

- Date objects represent instants in time.
- Component constructor months are zero-based.
- Timestamps are milliseconds from the Unix epoch.
- Use ISO date-time strings with explicit timezones for reliable exchange.

| Previous | Next |
| --- | --- |
| [Use JavaScript Strict Mode](060-use-javascript-strict-mode.md) | [Choose Clear JavaScript Date Formats](062-choose-clear-javascript-date-formats.md) |
## References

- [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
