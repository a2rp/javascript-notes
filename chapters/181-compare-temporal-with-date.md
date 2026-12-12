# Chapter 181 - Compare Temporal with Date

| Previous | Next |
| --- | --- |
| [Learn Why Temporal Exists](180-learn-why-temporal-exists.md) | [Measure Time with Temporal Duration](182-measure-time-with-temporal-duration.md) |

`Date` remains widely used and is supported in old JavaScript environments. Temporal offers separate immutable types for plain dates, times, exact instants, and zoned date-times. It is useful to understand both when maintaining existing code.

## Key differences

- A `Date` stores an epoch-millisecond timestamp. Its local getters use the host time zone, while UTC methods use UTC.
- A `Date` object is mutable through methods such as `setDate()`.
- `Temporal.Instant` stores exact time at nanosecond precision.
- `Temporal.PlainDate` represents a date without an implicit time zone.
- `Temporal.ZonedDateTime` keeps a named time zone for calendar operations.
- Temporal objects are immutable and use methods such as `.add()` to derive new values.

~~~js
const legacy = new Date("2026-12-20T15:00:00Z");
const instant = Temporal.Instant.from(legacy.toISOString());
const localView = instant.toZonedDateTimeISO("Asia/Kolkata");

console.log(legacy.toISOString());
console.log(localView.toString());
~~~

Never assume a `Date` constructor string without an offset has the same meaning in every environment. For new code, explicitly decide whether the input is local, UTC, or tied to a named time zone.

## Convert at system boundaries

~~~js
const instant = Temporal.Instant.from("2026-12-20T15:00Z");
const dateForLegacyLibrary = new Date(instant.epochMilliseconds);
~~~

Converting an instant to `Date` loses sub-millisecond precision. Keep the Temporal value internally when precision matters and convert only at an API boundary that requires `Date`.

## Exercises with answers

1. **What does a JavaScript `Date` store?** An epoch timestamp in milliseconds.
2. **Which Temporal type is closest to a `Date`'s exact-time meaning?** `Temporal.Instant`.
3. **What information is lost converting an `Instant` to `Date`?** Precision finer than milliseconds.

### Coding challenge with solution

Turn a legacy `Date` into a named-zone local display without changing its instant.

~~~js
const legacyDate = new Date("2026-12-20T15:00:00Z");
const exactTime = Temporal.Instant.from(legacyDate.toISOString());
const kolkataTime = exactTime.toZonedDateTimeISO("Asia/Kolkata");
console.log(kolkataTime.toString());
~~~

| Previous | Next |
| --- | --- |
| [Learn Why Temporal Exists](180-learn-why-temporal-exists.md) | [Measure Time with Temporal Duration](182-measure-time-with-temporal-duration.md) |
## References

- [Temporal and legacy Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal)
