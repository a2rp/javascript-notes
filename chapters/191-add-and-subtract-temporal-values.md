# Chapter 191 - Add and Subtract Temporal Values

| Previous | Next |
| --- | --- |
| [Read the Current Time with Temporal.Now](190-read-the-current-time-with-temporal-now.md) | [Find Differences Between Dates and Times](192-find-differences-between-dates-and-times.md) |

Temporal values are immutable. Methods such as `.add()`, `.subtract()`, and `.with()` produce a new value and leave the original unchanged. Choose calendar units for calendar changes and clock units for elapsed-time changes.

## Add to a date

~~~js
const startDate = Temporal.PlainDate.from("2027-01-31");
const nextMonth = startDate.add({ months: 1 });
const laterDate = startDate.add({ weeks: 2, days: 3 });

console.log(startDate.toString());
console.log(nextMonth.toString());
console.log(laterDate.toString());
~~~

Adding months may need to constrain or reject an invalid day. Use `{ overflow: "reject" }` when silently adjusting would be incorrect.

## Change a field with `with`

~~~js
const meeting = Temporal.PlainDateTime.from("2027-01-31T09:00");
const afternoonMeeting = meeting.with({ hour: 14, minute: 30 });
console.log(afternoonMeeting.toString());
~~~

## Time-zone-aware arithmetic

For a zoned appointment, adding one calendar day aims to preserve local clock time. Adding 24 hours means exactly 24 elapsed hours. Around daylight saving changes, these may produce different local times.

~~~js
const appointment = Temporal.ZonedDateTime.from(
    "2026-03-07T12:00-05:00[America/New_York]",
);
const nextLocalDay = appointment.add({ days: 1 });
const after24Hours = appointment.add({ hours: 24 });
~~~

## Exercises with answers

1. **Does `.add()` mutate the receiver?** No, it returns a new Temporal value.
2. **Which unit expresses a 24-hour elapsed interval?** `{ hours: 24 }`.
3. **Which unit is suited to the next calendar day at the same local time?** `{ days: 1 }` on a `ZonedDateTime`.

### Coding challenge with solution

Move a due date forward by one month and four days while preserving the original.

~~~js
const due = Temporal.PlainDate.from("2027-01-12");
const revisedDue = due.add({ months: 1, days: 4 });
console.log(`Original: ${due}`);
console.log(`Revised: ${revisedDue}`);
~~~

| Previous | Next |
| --- | --- |
| [Read the Current Time with Temporal.Now](190-read-the-current-time-with-temporal-now.md) | [Find Differences Between Dates and Times](192-find-differences-between-dates-and-times.md) |
## References

- [Temporal arithmetic cookbook](https://tc39.es/proposal-temporal/docs/cookbook.html)
