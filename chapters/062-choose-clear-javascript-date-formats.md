# Chapter 062 - Choose Clear JavaScript Date Formats

| Previous | Next |
| --- | --- |
| [Create and Read JavaScript Dates](061-create-and-read-javascript-dates.md) | [Read JavaScript Date Parts](063-read-javascript-date-parts.md) |

Date strings can be ambiguous when people write month, day, and year in different orders. For data exchange, use ISO 8601 strings. For people, format a Date according to the audience's locale.

## ISO date strings

~~~js
const date = new Date("2025-12-05");
const instant = new Date("2025-12-05T14:20:00Z");

console.log(date.toISOString());
console.log(instant.toISOString());
~~~

The standard order is year-month-day. A Z suffix indicates UTC. An explicit offset such as +05:30 identifies a local offset from UTC:

~~~js
const localMeeting = new Date("2025-12-05T19:50:00+05:30");
console.log(localMeeting.toISOString()); // 2025-12-05T14:20:00.000Z
~~~

## Avoid ambiguous input

~~~js
// Avoid relying on strings such as these:
// new Date("05/12/2025")
// new Date("12/05/2025")
~~~

Different regions may read these as May 12 or December 5. Do not use locale display strings as a data format.

## Display for a locale

~~~js
const eventDate = new Date("2025-12-05T14:20:00Z");
const formatter = new Intl.DateTimeFormat("en-IN", {
    dateStyle: "long",
    timeStyle: "short",
    timeZone: "Asia/Kolkata",
});

console.log(formatter.format(eventDate));
~~~

Intl.DateTimeFormat provides localized display. Choose a timezone explicitly when the same instant must be shown consistently.

## Date-only values and instants differ

A birthday such as 2000-06-15 is a calendar date. A meeting such as 2025-12-05T14:20:00Z is an instant. A Date object represents an instant; displaying it in another timezone can change the calendar day. For dates without a time, handle the calendar components intentionally.

## Exercises with solutions

### Exercise 1

Write an unambiguous UTC date-time string for 2025-08-10 at 09:00 UTC.

~~~js
const appointment = new Date("2025-08-10T09:00:00Z");
console.log(appointment.toISOString());
~~~

### Exercise 2

Format a date for a reader in India.

~~~js
const day = new Date("2025-08-10T00:00:00Z");
const display = new Intl.DateTimeFormat("en-IN", {
    dateStyle: "long",
    timeZone: "Asia/Kolkata",
});
console.log(display.format(day));
~~~

## Coding challenge - Share a scheduled time

Create a meeting from an explicit offset and print its normalized UTC representation:

~~~js
const meeting = new Date("2025-08-10T14:30:00+05:30");
console.log(meeting.toISOString()); // 2025-08-10T09:00:00.000Z
~~~

## Key takeaways

- Use ISO strings for machine-readable dates.
- Include a timezone when representing an instant.
- Use Intl.DateTimeFormat for human-friendly localized display.
- A calendar date and a timestamp are different kinds of information.

| Previous | Next |
| --- | --- |
| [Create and Read JavaScript Dates](061-create-and-read-javascript-dates.md) | [Read JavaScript Date Parts](063-read-javascript-date-parts.md) |
## References

- [Date time string format](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date#date_time_string_format)
