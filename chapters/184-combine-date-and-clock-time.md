# Chapter 184 - Combine Date and Clock Time

| Previous | Next |
| --- | --- |
| [Represent Exact Time with Temporal.Instant](183-represent-exact-time-with-temporal-instant.md) | [Work with Calendar Dates](185-work-with-calendar-dates.md) |

`Temporal.PlainDateTime` represents a calendar date and wall-clock time without a time zone. It is suitable for a time entered on a form before a location is chosen, or for a local value whose zone is intentionally not known.

## Create and read fields

~~~js
const classStarts = Temporal.PlainDateTime.from("2026-12-20T09:30");
console.log(classStarts.year); // 2026
console.log(classStarts.month); // 12
console.log(classStarts.day); // 20
console.log(classStarts.hour); // 9
~~~

You can also create a value from an object:

~~~js
const appointment = Temporal.PlainDateTime.from({
    year: 2027,
    month: 1,
    day: 15,
    hour: 14,
    minute: 45,
});
~~~

## Derive new values

~~~js
const rescheduled = classStarts.with({ hour: 10 }).add({ minutes: 30 });
console.log(classStarts.toString()); // Original remains unchanged
console.log(rescheduled.toString());
~~~

A `PlainDateTime` cannot determine the exact moment until a time zone is supplied. Use `toZonedDateTime()` when the location matters, and consider daylight saving gaps or repeated local times.

~~~js
const inKolkata = classStarts.toZonedDateTime("Asia/Kolkata");
~~~

## Exercises with answers

1. **Does `PlainDateTime` contain a time zone?** No.
2. **What method returns a modified date-time without mutating the original?** `.with()` or `.add()` returns a new value.
3. **What extra information is needed to map a local date-time to an exact instant?** A time zone, and rules for any ambiguous or nonexistent local time.

### Coding challenge with solution

Create a class start time and derive its end 75 minutes later.

~~~js
const start = Temporal.PlainDateTime.from("2026-12-20T09:30");
const end = start.add({ minutes: 75 });
console.log(`Start: ${start}`);
console.log(`End: ${end}`);
~~~

| Previous | Next |
| --- | --- |
| [Represent Exact Time with Temporal.Instant](183-represent-exact-time-with-temporal-instant.md) | [Work with Calendar Dates](185-work-with-calendar-dates.md) |
## References

- [Temporal.PlainDateTime](https://tc39.es/proposal-temporal/docs/plaindatetime.html)
