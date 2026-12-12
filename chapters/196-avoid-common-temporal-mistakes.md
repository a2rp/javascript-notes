# Chapter 196 - Avoid Common Temporal Mistakes

| Previous | Next |
| --- | --- |
| [Format Temporal Values](195-format-temporal-values.md) | [Migrate Existing Date Code](197-migrate-existing-date-code.md) |

Temporal prevents some date and time bugs, but code still needs to choose the right type and meaning. These common mistakes can lead to incorrect schedules and displays.

## Match type to meaning

- Do not store a birthday as an instant. Use `PlainDate`.
- Do not store a flight departure as only a `PlainDateTime`. Include the airport's time zone with a `ZonedDateTime`.
- Do not use an `Instant` when you need local calendar fields without selecting a zone.
- Do not use a fixed offset as a replacement for an IANA zone when future local rules matter.

## Distinguish a calendar day from 24 hours

~~~js
const appointment = Temporal.ZonedDateTime.from(
    "2026-03-07T12:00-05:00[America/New_York]",
);
const nextCalendarDay = appointment.add({ days: 1 });
const after24Hours = appointment.add({ hours: 24 });
~~~

Near a daylight saving transition, the local results can differ. Decide whether the requirement means the same clock time on the next calendar day or 24 elapsed hours later.

## Avoid accidental assumptions

- Do not compare Temporal objects with `===` to test value equality. Use `.equals()` or a static `.compare()` method.
- Do not assume adding one month always produces a matching day number. Choose constrain or reject overflow behavior.
- Do not convert between a local time and an instant without a time zone.
- Do not assume Temporal is available in every target runtime. Check or provide a polyfill.
- Do not use localized display strings as persisted machine data.

## Exercises with answers

1. **What type should hold a day-only birthday?** `Temporal.PlainDate`.
2. **Is `{ days: 1 }` always exactly 24 hours in a named zone?** No, daylight saving transitions can change the elapsed hours in a calendar day.
3. **How do you compare two Temporal values for value equality?** Use the relevant `.equals()` method.

### Coding challenge with solution

Choose whether to schedule the next appointment at the same local time or 24 exact hours later.

~~~js
const current = Temporal.ZonedDateTime.from(
    "2026-03-07T12:00-05:00[America/New_York]",
);
const sameLocalTimeTomorrow = current.add({ days: 1 });
const exactlyOneDayLater = current.add({ hours: 24 });

console.log(`Same local time tomorrow: ${sameLocalTimeTomorrow.toString()}`);
console.log(`24 hours later: ${exactlyOneDayLater.toString()}`);
~~~

| Previous | Next |
| --- | --- |
| [Format Temporal Values](195-format-temporal-values.md) | [Migrate Existing Date Code](197-migrate-existing-date-code.md) |
## References

- [Temporal documentation: common date-time concepts](https://tc39.es/proposal-temporal/docs/)
