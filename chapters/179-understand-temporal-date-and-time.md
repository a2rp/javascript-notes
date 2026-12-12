# Chapter 179 - Understand Temporal Date and Time

| Previous | Next |
| --- | --- |
| [Run Background Work with Web Workers](178-run-background-work-with-web-workers.md) | [Learn Why Temporal Exists](180-learn-why-temporal-exists.md) |

Temporal is JavaScript's modern API for modeling dates, times, time zones, and durations. Its types make an important distinction: a calendar date, a wall-clock time, and an exact moment are different kinds of information. Temporal values are immutable, so operations return new values rather than changing the original.

## Temporal types at a glance

- `Temporal.Instant` represents one exact point on the UTC timeline.
- `Temporal.PlainDate` represents a calendar date without a time or zone.
- `Temporal.PlainTime` represents a clock time without a date or zone.
- `Temporal.PlainDateTime` combines a date and clock time without a zone.
- `Temporal.ZonedDateTime` combines a local date and time, a time zone, and an exact moment.
- `Temporal.Duration` represents a length of time.

~~~js
const birthday = Temporal.PlainDate.from("2001-04-12");
const meetingTime = Temporal.PlainTime.from("14:30");
const elapsed = Temporal.Duration.from({ minutes: 45 });

console.log(birthday.toString());
console.log(meetingTime.toString());
console.log(elapsed.toString());
~~~

## Check the runtime

Temporal has reached Stage 4 and is part of the ECMAScript standard, but runtimes adopt features at different times. Check for it or use a vetted polyfill when targeting older environments.

~~~js
if (typeof Temporal === "undefined") {
    console.log("This runtime needs a Temporal polyfill.");
} else {
    console.log("Temporal is available.");
}
~~~

Choose the narrowest type that matches the data. A birthday does not need a time zone. A live broadcast needs an exact instant. A weekly local appointment needs a time zone to preserve local clock time across daylight saving changes.

## Exercises with answers

1. **Which type represents one exact moment?** `Temporal.Instant`.
2. **Which type represents a birthday without time-of-day?** `Temporal.PlainDate`.
3. **Do Temporal operations mutate the original value?** No, Temporal values are immutable.

### Coding challenge with solution

Create an appointment date, a local start time, and a duration as separate values.

~~~js
const date = Temporal.PlainDate.from("2026-12-20");
const start = Temporal.PlainTime.from("09:15");
const length = Temporal.Duration.from({ minutes: 50 });

console.log(`Appointment: ${date} at ${start} for ${length}`);
~~~

| Previous | Next |
| --- | --- |
| [Run Background Work with Web Workers](178-run-background-work-with-web-workers.md) | [Learn Why Temporal Exists](180-learn-why-temporal-exists.md) |
## References

- [Temporal documentation](https://tc39.es/proposal-temporal/docs/)
