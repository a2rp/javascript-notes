# Chapter 064 - Change JavaScript Dates with Setters

| Previous | Next |
| --- | --- |
| [Read JavaScript Date Parts](063-read-javascript-date-parts.md) | [Review JavaScript Date Methods](065-review-javascript-date-methods.md) |

Date setter methods change a component on an existing Date object. They mutate that object and return its updated timestamp.

## Set a date component

~~~js
const date = new Date("2025-01-10T00:00:00Z");
date.setUTCDate(15);

console.log(date.toISOString()); // 2025-01-15T00:00:00.000Z
~~~

Use setUTC methods when you want UTC calculations. The local setters such as setDate and setHours use the environment's timezone.

## Set month and year

~~~js
const date = new Date("2025-01-10T00:00:00Z");
date.setUTCMonth(5); // June because indexes start at 0
date.setUTCFullYear(2026);

console.log(date.toISOString()); // 2026-06-10T00:00:00.000Z
~~~

If a target month has fewer days than the current date, the date may overflow into the following month. Set the day to 1 before changing the month when that overflow would be unwanted.

## Set time components

~~~js
const start = new Date("2025-04-01T08:00:00Z");
start.setUTCHours(10, 30, 0, 0);
console.log(start.toISOString()); // 2025-04-01T10:30:00.000Z
~~~

## Add a duration using timestamps

For a fixed number of milliseconds, timestamp arithmetic is direct:

~~~js
const start = new Date("2025-04-01T08:00:00Z");
const afterOneHour = new Date(start.getTime() + 60 * 60 * 1000);
console.log(afterOneHour.toISOString());
~~~

Calendar days around daylight-saving transitions are not always exactly 24 hours in local time. Choose UTC or a timezone-aware date-time library when calendar rules matter.

## Exercises with solutions

### Exercise 1

Change the year to 2030.

~~~js
const date = new Date("2025-05-12T00:00:00Z");
date.setUTCFullYear(2030);
console.log(date.getUTCFullYear()); // 2030
~~~

### Exercise 2

Set the UTC time to 18:15.

~~~js
const date = new Date("2025-05-12T00:00:00Z");
date.setUTCHours(18, 15, 0, 0);
console.log(date.toISOString()); // 2025-05-12T18:15:00.000Z
~~~

## Coding challenge - Schedule a reminder

Create a copy of a start instant and add 45 minutes without changing the original:

~~~js
const start = new Date("2025-06-01T09:00:00Z");
const reminder = new Date(start.getTime() + 45 * 60 * 1000);
console.log(start.toISOString()); // 2025-06-01T09:00:00.000Z
console.log(reminder.toISOString()); // 2025-06-01T09:45:00.000Z
~~~

## Key takeaways

- Date setter methods mutate the Date object.
- UTC setters avoid local timezone differences.
- Month indexes start at 0 and component changes can overflow.
- Use timestamp arithmetic for fixed durations, with care around local calendar rules.

| Previous | Next |
| --- | --- |
| [Read JavaScript Date Parts](063-read-javascript-date-parts.md) | [Review JavaScript Date Methods](065-review-javascript-date-methods.md) |
## References

- [Date setters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date#instance_methods)
