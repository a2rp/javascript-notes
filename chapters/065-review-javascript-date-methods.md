# Chapter 065 - Review JavaScript Date Methods

| Previous | Next |
| --- | --- |
| [Change JavaScript Dates with Setters](064-change-javascript-dates-with-setters.md) | [Store Ordered Data in JavaScript Arrays](066-store-ordered-data-in-javascript-arrays.md) |

This chapter gathers the Date methods used to create, read, format, and update dates. Use it as a quick guide while practicing.

## Create and compare

~~~js
const current = new Date();
const fromTimestamp = new Date(0);
const parsed = new Date("2025-01-01T00:00:00Z");

console.log(Date.now());
console.log(parsed.getTime());
console.log(fromTimestamp.toISOString());
~~~

Subtract timestamps to compare elapsed time. Date objects can also be compared directly, but getTime makes the numeric comparison explicit.

## Read common parts

~~~js
const date = new Date("2025-09-18T13:25:40Z");

console.log(date.getUTCFullYear());
console.log(date.getUTCMonth()); // zero-based
console.log(date.getUTCDate()); // day of month
console.log(date.getUTCDay()); // weekday index
console.log(date.getUTCHours());
console.log(date.getUTCMinutes());
~~~

Use matching UTC getters and setters when working with UTC values. Local versions use the system timezone.

## Format output

~~~js
const date = new Date("2025-09-18T13:25:40Z");

console.log(date.toISOString());
console.log(date.toUTCString());
console.log(date.toLocaleDateString("en-IN", { timeZone: "Asia/Kolkata" }));
~~~

toISOString returns a standard UTC string. Locale methods are for people and can vary by locale and runtime settings.

## Change a date

~~~js
const deadline = new Date("2025-09-18T13:25:40Z");
deadline.setUTCDate(deadline.getUTCDate() + 7);
console.log(deadline.toISOString());
~~~

Setters can normalize out-of-range values, but understand their mutation and overflow behavior. For complex timezone and calendar requirements, use a well-chosen date-time library.

## Validate parsed values

An invalid date has a timestamp of NaN:

~~~js
const invalid = new Date("not a date");
console.log(Number.isNaN(invalid.getTime())); // true
~~~

## Exercises with solutions

### Exercise 1

Check whether an input created a valid Date.

~~~js
const inputDate = new Date("2025-03-20T12:00:00Z");
const isValid = !Number.isNaN(inputDate.getTime());
console.log(isValid); // true
~~~

### Exercise 2

Print a date as an ISO UTC string.

~~~js
const event = new Date("2025-03-20T12:00:00Z");
console.log(event.toISOString());
~~~

## Coding challenge - One-week deadline

Copy an event date, move the copy forward by seven UTC calendar days, and preserve the original:

~~~js
const event = new Date("2025-10-01T09:00:00Z");
const deadline = new Date(event.getTime());
deadline.setUTCDate(deadline.getUTCDate() + 7);

console.log(event.toISOString()); // 2025-10-01T09:00:00.000Z
console.log(deadline.toISOString()); // 2025-10-08T09:00:00.000Z
~~~

## Key takeaways

- Use Date.now or getTime for timestamps.
- Use UTC methods for timezone-independent component work.
- Use ISO formatting for data exchange and locale formatting for people.
- Validate uncertain date input by checking its timestamp for NaN.

| Previous | Next |
| --- | --- |
| [Change JavaScript Dates with Setters](064-change-javascript-dates-with-setters.md) | [Store Ordered Data in JavaScript Arrays](066-store-ordered-data-in-javascript-arrays.md) |
## References

- [Date reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
