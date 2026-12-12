# Chapter 194 - Convert Between Temporal Types

| Previous | Next |
| --- | --- |
| [Compare Temporal Values](193-compare-temporal-values.md) | [Format Temporal Values](195-format-temporal-values.md) |

Conversions can discard information. Converting an exact instant to a date needs a time zone. Converting a local date-time to an instant also needs a time zone and a choice for ambiguous or skipped times.

## Convert an instant to local fields

~~~js
const instant = Temporal.Instant.from("2027-04-02T10:00Z");
const inKolkata = instant.toZonedDateTimeISO("Asia/Kolkata");
const localDate = inKolkata.toPlainDate();
const localTime = inKolkata.toPlainTime();
console.log(localDate.toString());
console.log(localTime.toString());
~~~

## Combine a date and time

~~~js
const date = Temporal.PlainDate.from("2027-04-02");
const time = Temporal.PlainTime.from("15:30");
const localDateTime = date.toPlainDateTime(time);
const zonedMeeting = localDateTime.toZonedDateTime("Asia/Kolkata");
~~~

Converting a `ZonedDateTime` to `PlainDate` or `PlainTime` intentionally drops the zone and exact-time information. Keep the original if that information is needed later.

## Interoperate with `Date`

~~~js
const legacyDate = new Date("2027-04-02T10:00:00Z");
const temporalInstant = Temporal.Instant.from(legacyDate.toISOString());
const backToDate = new Date(temporalInstant.epochMilliseconds);
~~~

`Date` uses millisecond precision. Converting from an instant can lose finer sub-millisecond precision.

## Exercises with answers

1. **What zone is needed to turn an instant into local calendar fields?** The target time zone.
2. **What does converting a zoned value to `PlainDate` discard?** Its time, time zone, and exact-instant information.
3. **What precision can be lost converting to `Date`?** Precision finer than milliseconds.

### Coding challenge with solution

Combine a date and time, assign a time zone, then get its exact instant.

~~~js
const classDate = Temporal.PlainDate.from("2027-04-02");
const classTime = Temporal.PlainTime.from("15:30");
const localClass = classDate.toPlainDateTime(classTime);
const zonedClass = localClass.toZonedDateTime("Asia/Kolkata");
console.log(zonedClass.toInstant().toString());
~~~

| Previous | Next |
| --- | --- |
| [Compare Temporal Values](193-compare-temporal-values.md) | [Format Temporal Values](195-format-temporal-values.md) |
## References

- [Temporal conversions](https://tc39.es/proposal-temporal/docs/cookbook.html)
