# Chapter 180 - Learn Why Temporal Exists

| Previous | Next |
| --- | --- |
| [Understand Temporal Date and Time](179-understand-temporal-date-and-time.md) | [Compare Temporal with Date](181-compare-temporal-with-date.md) |

Temporal separates values that old date code often mixes together. The built-in `Date` represents an instant as milliseconds from the epoch, while many of its methods display or edit that instant using a local time zone. This can make date-only tasks and daylight saving arithmetic confusing.

## Pick a type based on meaning

~~~js
const releaseDay = Temporal.PlainDate.from("2026-12-20");
const officeOpens = Temporal.PlainTime.from("09:00");
const launchMoment = Temporal.Instant.from("2026-12-20T14:00Z");
const localMeeting = Temporal.ZonedDateTime.from(
    "2026-12-20T09:00-05:00[America/New_York]",
);
~~~

These values answer different questions. `releaseDay` is a date on a calendar. `officeOpens` is a repeating wall-clock time. `launchMoment` is an exact instant. `localMeeting` also remembers the named zone and its rules.

## Immutable values

~~~js
const original = Temporal.PlainDate.from("2026-01-31");
const followingMonth = original.add({ months: 1 });

console.log(original.toString()); // 2026-01-31
console.log(followingMonth.toString()); // 2026-02-28
~~~

The calculation returns a new date and constrains the day to a valid date by default. Options can request rejection instead. Immutability helps avoid hidden changes to shared values.

## Exercises with answers

1. **Why is a birthday usually a `PlainDate` instead of a `Date`?** A birthday has no time or time zone.
2. **Which type preserves a location's time-zone rules?** `Temporal.ZonedDateTime`.
3. **Does `.add()` change the date it is called on?** No, it returns another value.

### Coding challenge with solution

Model a daily opening time, a date for a public event, and its scheduled instant.

~~~js
const openingTime = Temporal.PlainTime.from("08:30");
const eventDate = Temporal.PlainDate.from("2027-01-15");
const eventInstant = Temporal.Instant.from("2027-01-15T16:00Z");

console.log(openingTime.toString());
console.log(eventDate.toString());
console.log(eventInstant.toString());
~~~

| Previous | Next |
| --- | --- |
| [Understand Temporal Date and Time](179-understand-temporal-date-and-time.md) | [Compare Temporal with Date](181-compare-temporal-with-date.md) |
## References

- [Temporal proposal overview](https://tc39.es/proposal-temporal/)
