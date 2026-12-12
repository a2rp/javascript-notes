# Chapter 189 - Work with Time Zones

| Previous | Next |
| --- | --- |
| [Work with Clock Times](188-work-with-clock-times.md) | [Read the Current Time with Temporal.Now](190-read-the-current-time-with-temporal-now.md) |

`Temporal.ZonedDateTime` represents an exact moment together with a local calendar date and clock time in a named time zone. Use an IANA time zone such as `Asia/Kolkata` or `America/New_York` for real locations. A fixed offset does not carry future daylight saving or political time-zone rules.

## Create and convert a zoned value

~~~js
const appointment = Temporal.ZonedDateTime.from(
    "2026-12-20T09:00-05:00[America/New_York]",
);
console.log(appointment.timeZoneId);
console.log(appointment.toInstant().toString());
~~~

Convert the same instant to another zone with `withTimeZone()`. The instant stays fixed while local clock fields change.

~~~js
const inTokyo = appointment.withTimeZone("Asia/Tokyo");
console.log(inTokyo.toString());
~~~

## Daylight saving and arithmetic

Calendar arithmetic keeps the expected local time and adjusts according to zone rules. Elapsed-time arithmetic adds exact hours.

~~~js
const beforeChange = Temporal.ZonedDateTime.from(
    "2026-03-07T12:00-05:00[America/New_York]",
);
console.log(beforeChange.add({ days: 1 }).toString());
console.log(beforeChange.add({ hours: 24 }).toString());
~~~

Near daylight saving transitions, these results may have different wall-clock times. For ambiguous or nonexistent local times, Temporal provides disambiguation options. Choose behavior deliberately for scheduling software.

## Exercises with answers

1. **Which type keeps both an instant and a named zone?** `Temporal.ZonedDateTime`.
2. **Does `withTimeZone()` change the instant?** No, it changes the local representation.
3. **Why prefer a named zone over a fixed offset for future appointments?** Named zones include date-specific daylight saving and local rule changes.

### Coding challenge with solution

Create a New York appointment and show the same instant in Kolkata.

~~~js
const newYorkTime = Temporal.ZonedDateTime.from(
    "2026-12-20T09:00-05:00[America/New_York]",
);
const kolkataTime = newYorkTime.withTimeZone("Asia/Kolkata");
console.log(`New York: ${newYorkTime.toString()}`);
console.log(`Kolkata: ${kolkataTime.toString()}`);
~~~

| Previous | Next |
| --- | --- |
| [Work with Clock Times](188-work-with-clock-times.md) | [Read the Current Time with Temporal.Now](190-read-the-current-time-with-temporal-now.md) |
## References

- [Temporal.ZonedDateTime](https://tc39.es/proposal-temporal/docs/zoneddatetime.html)
