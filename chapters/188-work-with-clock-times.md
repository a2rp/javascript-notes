# Chapter 188 - Work with Clock Times

| Previous | Next |
| --- | --- |
| [Represent a Month and Day](187-represent-a-month-and-day.md) | [Work with Time Zones](189-work-with-time-zones.md) |

`Temporal.PlainTime` represents a wall-clock time without a date or time zone. Use it for a store's opening time or a time-of-day value entered on a form.

## Create and inspect a time

~~~js
const opening = Temporal.PlainTime.from("09:30");
console.log(opening.hour);
console.log(opening.minute);
console.log(opening.toString());
~~~

Temporal supports fractional-second precision up to nanoseconds.

~~~js
const preciseTime = Temporal.PlainTime.from("09:30:12.123456789");
console.log(preciseTime.second);
console.log(preciseTime.millisecond);
console.log(preciseTime.microsecond);
console.log(preciseTime.nanosecond);
~~~

## Change and compare times

~~~js
const laterOpening = opening.add({ minutes: 45 });
const closing = Temporal.PlainTime.from("17:00");
console.log(Temporal.PlainTime.compare(laterOpening, closing));
~~~

Adding a duration to a plain time wraps within the 24-hour day. If you need to know which date the result lands on, combine the time with a `PlainDate` or `PlainDateTime`.

## Exercises with answers

1. **Does `PlainTime` include a date?** No.
2. **What precision can Temporal represent?** Down to nanoseconds.
3. **What should you use when crossing midnight matters?** Combine the time with a date, such as with `PlainDateTime`.

### Coding challenge with solution

Add 45 minutes to a shop opening time and compare it with 10:00.

~~~js
const startsAt = Temporal.PlainTime.from("09:30");
const afterSetup = startsAt.add({ minutes: 45 });
const appointment = Temporal.PlainTime.from("10:00");

console.log(afterSetup.toString());
console.log(Temporal.PlainTime.compare(afterSetup, appointment) > 0);
~~~

| Previous | Next |
| --- | --- |
| [Represent a Month and Day](187-represent-a-month-and-day.md) | [Work with Time Zones](189-work-with-time-zones.md) |
## References

- [Temporal.PlainTime](https://tc39.es/proposal-temporal/docs/plaintime.html)
