# Chapter 063 - Read JavaScript Date Parts

| Previous | Next |
| --- | --- |
| [Choose Clear JavaScript Date Formats](062-choose-clear-javascript-date-formats.md) | [Change JavaScript Dates with Setters](064-change-javascript-dates-with-setters.md) |

Date getter methods read a component from a Date object. Most get methods use the local timezone; UTC variants read the same instant using UTC.

## Read the calendar date

~~~js
const date = new Date("2025-07-20T12:30:00Z");

console.log(date.getFullYear());
console.log(date.getMonth()); // 0 through 11
console.log(date.getDate()); // day of the month, 1 through 31
console.log(date.getDay()); // weekday, Sunday is 0
~~~

getDate returns the day number within the month. getDay returns the weekday index. These names are easy to confuse.

## Read the time

~~~js
const now = new Date();

console.log(now.getHours());
console.log(now.getMinutes());
console.log(now.getSeconds());
console.log(now.getMilliseconds());
~~~

These values use the local timezone. For predictable UTC components, use getUTCHours, getUTCDate, and the related UTC methods.

## Read the timestamp

~~~js
const event = new Date("2025-01-01T00:00:00Z");
console.log(event.getTime()); // milliseconds since the epoch
console.log(Date.now()); // current timestamp in milliseconds
~~~

Subtract timestamps to find elapsed milliseconds:

~~~js
const elapsedMs = new Date("2025-01-01T00:00:02Z").getTime()
    - new Date("2025-01-01T00:00:00Z").getTime();

console.log(elapsedMs); // 2000
~~~

## UTC getters

~~~js
const fixedInstant = new Date("2025-07-20T12:30:00Z");
console.log(fixedInstant.getUTCHours()); // 12
console.log(fixedInstant.getUTCMonth()); // 6
~~~

Use the UTC methods when the value must not change according to the computer's local timezone.

## Exercises with solutions

### Exercise 1

Print the year and day of month for a known date.

~~~js
const launch = new Date("2024-03-14T00:00:00Z");
console.log(launch.getUTCFullYear()); // 2024
console.log(launch.getUTCDate()); // 14
~~~

### Exercise 2

Get the weekday number using UTC.

~~~js
const day = new Date("2025-01-01T00:00:00Z");
console.log(day.getUTCDay()); // 3, Wednesday
~~~

## Coding challenge - Print a UTC date summary

Build a summary without accidentally mixing local and UTC components:

~~~js
const instant = new Date("2025-10-09T16:45:00Z");
const summary =
    instant.getUTCFullYear() + "-" +
    String(instant.getUTCMonth() + 1).padStart(2, "0") + "-" +
    String(instant.getUTCDate()).padStart(2, "0");

console.log(summary); // 2025-10-09
~~~

## Key takeaways

- getDate reads the day of a month; getDay reads the weekday.
- Month indexes start at 0.
- Local getters depend on the machine's timezone.
- UTC getters provide consistent UTC components.

| Previous | Next |
| --- | --- |
| [Choose Clear JavaScript Date Formats](062-choose-clear-javascript-date-formats.md) | [Change JavaScript Dates with Setters](064-change-javascript-dates-with-setters.md) |
## References

- [Date getters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date#instance_methods)
