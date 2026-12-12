# Chapter 183 - Represent Exact Time with Temporal.Instant

| Previous | Next |
| --- | --- |
| [Measure Time with Temporal Duration](182-measure-time-with-temporal-duration.md) | [Combine Date and Clock Time](184-combine-date-and-clock-time.md) |

`Temporal.Instant` represents one exact point on the UTC timeline. It does not include a calendar, location, or local clock time. Use it for timestamps such as when a message was received or a file was saved.

## Create and inspect an instant

~~~js
const launch = Temporal.Instant.from("2026-07-20T20:17:00Z");
console.log(launch.toString());
console.log(launch.epochMilliseconds);
console.log(launch.epochNanoseconds);
~~~

`Z` means UTC. An instant string must include an offset because a local wall-clock value alone does not identify one exact moment.

## Convert to local time

~~~js
const meeting = Temporal.Instant.from("2026-12-20T15:00:00Z");
const localMeeting = meeting.toZonedDateTimeISO("Asia/Kolkata");
console.log(localMeeting.toString());
~~~

The same instant can display as different local dates and times in different zones. Conversion changes the view, not the point on the timeline.

## Add elapsed time

~~~js
const later = launch.add({ hours: 3, minutes: 30 });
console.log(later.toString());
~~~

An instant is useful for exact elapsed-time calculations. Calendar units such as months need a calendar and reference point, so use a date or zoned date-time for calendar arithmetic.

## Exercises with answers

1. **Does an `Instant` store a time zone?** No.
2. **Why must an exact timestamp include an offset or `Z`?** A local date and time without a zone can correspond to different instants.
3. **How do you view an instant in a named zone?** Call `toZonedDateTimeISO(timeZone)`.

### Coding challenge with solution

Read a fixed UTC timestamp and display it in two time zones.

~~~js
const deliveryInstant = Temporal.Instant.from("2026-12-20T15:00:00Z");
const kolkataDelivery = deliveryInstant.toZonedDateTimeISO("Asia/Kolkata");
const tokyoDelivery = deliveryInstant.toZonedDateTimeISO("Asia/Tokyo");

console.log(`Kolkata: ${kolkataDelivery.toString()}`);
console.log(`Tokyo: ${tokyoDelivery.toString()}`);
~~~

| Previous | Next |
| --- | --- |
| [Measure Time with Temporal Duration](182-measure-time-with-temporal-duration.md) | [Combine Date and Clock Time](184-combine-date-and-clock-time.md) |
## References

- [Temporal.Instant](https://tc39.es/proposal-temporal/docs/instant.html)
