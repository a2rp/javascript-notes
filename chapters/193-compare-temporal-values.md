# Chapter 193 - Compare Temporal Values

| Previous | Next |
| --- | --- |
| [Find Differences Between Dates and Times](192-find-differences-between-dates-and-times.md) | [Convert Between Temporal Types](194-convert-between-temporal-types.md) |

Temporal types provide static `.compare(one, two)` methods that return a negative number, zero, or a positive number. Use `.equals(other)` to test equality of values. Temporal objects are immutable objects, so `===` tests whether two variables point to the same object, not whether their represented values match.

## Compare dates and instants

~~~js
const firstDate = Temporal.PlainDate.from("2027-04-02");
const secondDate = Temporal.PlainDate.from("2027-04-12");
console.log(Temporal.PlainDate.compare(firstDate, secondDate)); // negative
console.log(firstDate.equals(secondDate)); // false

const firstMoment = Temporal.Instant.from("2027-04-02T10:00Z");
const secondMoment = Temporal.Instant.from("2027-04-02T10:00Z");
console.log(firstMoment.equals(secondMoment)); // true
~~~

## Sort values

~~~js
const dates = [
    Temporal.PlainDate.from("2027-04-12"),
    Temporal.PlainDate.from("2027-03-01"),
    Temporal.PlainDate.from("2027-04-02"),
];

dates.sort(Temporal.PlainDate.compare);
console.log(dates.map((date) => date.toString()));
~~~

Compare like types and with a clear meaning. To compare durations containing months or years, a reference point may be required because their lengths depend on a calendar date.

## Exercises with answers

1. **What does `PlainDate.compare(a, b)` return when `a` is earlier?** A negative number, commonly `-1`.
2. **Why can `a === b` be false for equal Temporal values?** They may be separate object instances.
3. **How do you test value equality?** Use the type's `.equals()` method.

### Coding challenge with solution

Sort three exact event times from earliest to latest.

~~~js
const events = [
    Temporal.Instant.from("2027-04-02T12:00Z"),
    Temporal.Instant.from("2027-04-02T09:00Z"),
    Temporal.Instant.from("2027-04-02T10:30Z"),
];

events.sort(Temporal.Instant.compare);
console.log(events.map((event) => event.toString()));
~~~

| Previous | Next |
| --- | --- |
| [Find Differences Between Dates and Times](192-find-differences-between-dates-and-times.md) | [Convert Between Temporal Types](194-convert-between-temporal-types.md) |
## References

- [Temporal comparison methods](https://tc39.es/proposal-temporal/docs/)
