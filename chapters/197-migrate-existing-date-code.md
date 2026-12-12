# Chapter 197 - Migrate Existing Date Code

| Previous | Next |
| --- | --- |
| [Avoid Common Temporal Mistakes](196-avoid-common-temporal-mistakes.md) | [Understand Temporal Standards](198-understand-temporal-standards.md) |

Migrate date code by identifying what each value means before replacing constructors and methods. A `Date` always represents an exact timestamp, even when it was created from local calendar fields. Temporal lets the code express date-only, local-time, exact-time, and zoned-time meanings separately.

## Map old values to clear types

- A birthday or due date usually becomes `Temporal.PlainDate`.
- A daily opening time usually becomes `Temporal.PlainTime`.
- A UTC timestamp becomes `Temporal.Instant`.
- A future appointment in a location becomes `Temporal.ZonedDateTime`.
- A local date and time without a known location can be `Temporal.PlainDateTime`.

## Convert at an interop boundary

~~~js
const oldTimestamp = new Date("2027-04-02T10:00:00Z");
const instant = Temporal.Instant.from(oldTimestamp.toISOString());
const oldLibraryInput = new Date(instant.epochMilliseconds);
~~~

Converting an instant to `Date` loses precision below one millisecond. When starting from a `Date`, convert to an instant first, then apply an explicit zone to get local calendar fields.

~~~js
const legacy = new Date();
const currentInstant = Temporal.Instant.from(legacy.toISOString());
const localValue = currentInstant.toZonedDateTimeISO("Asia/Kolkata");
~~~

## Change code in small steps

1. Add tests for existing date behavior, including time zone and daylight saving cases.
2. Label each value by meaning: date, local time, instant, or zoned event.
3. Convert one feature and keep conversion at its old API boundary.
4. Test server formats, stored data, and third-party libraries before removing `Date`.

`Date.getMonth()` is zero-based while Temporal months are one-based. Do not copy numeric fields blindly. Parse explicit ISO text or map each field with care.

## Exercises with answers

1. **What should be identified before migrating a `Date` value?** Whether it represents an exact timestamp, date-only value, local time, or zoned appointment.
2. **What does converting an `Instant` to `Date` lose?** Sub-millisecond precision.
3. **What is a major field mismatch to watch for?** `Date.getMonth()` is zero-based; Temporal month values are one-based.

### Coding challenge with solution

Convert an existing UTC `Date` to a display value in a chosen time zone.

~~~js
const savedDate = new Date("2027-04-02T10:00:00Z");
const savedInstant = Temporal.Instant.from(savedDate.toISOString());
const displayInTokyo = savedInstant
    .toZonedDateTimeISO("Asia/Tokyo")
    .toLocaleString("en-JP", { dateStyle: "medium", timeStyle: "short" });
console.log(displayInTokyo);
~~~

| Previous | Next |
| --- | --- |
| [Avoid Common Temporal Mistakes](196-avoid-common-temporal-mistakes.md) | [Understand Temporal Standards](198-understand-temporal-standards.md) |
## References

- [Temporal cookbook: converting from Date](https://tc39.es/proposal-temporal/docs/cookbook.html)
