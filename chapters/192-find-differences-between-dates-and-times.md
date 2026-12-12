# Chapter 192 - Find Differences Between Dates and Times

| Previous | Next |
| --- | --- |
| [Add and Subtract Temporal Values](191-add-and-subtract-temporal-values.md) | [Compare Temporal Values](193-compare-temporal-values.md) |

Use `.until()` to measure forward from one value to another, and `.since()` to measure backward. The result is a `Temporal.Duration`. Set `largestUnit` when you want the difference expressed in meaningful calendar units.

## Difference between dates

~~~js
const projectStart = Temporal.PlainDate.from("2027-01-10");
const projectEnd = Temporal.PlainDate.from("2027-03-05");

const elapsedDays = projectStart.until(projectEnd);
const calendarDifference = projectStart.until(projectEnd, { largestUnit: "month" });
console.log(elapsedDays.toString());
console.log(calendarDifference.toString());
~~~

`until()` and `since()` preserve direction. The result can be negative if the other value lies in the opposite direction.

## Round a difference

~~~js
const first = Temporal.PlainTime.from("09:10");
const second = Temporal.PlainTime.from("11:43");
const rounded = first.until(second, { largestUnit: "hour", smallestUnit: "minute" });
console.log(rounded.toString()); // PT2H33M
~~~

Calendar differences such as months depend on the endpoints and calendar. Avoid dividing a day count by a guessed number to compute months or years.

## Exercises with answers

1. **Which method measures from this value forward to another?** `.until(other)`.
2. **What type does a difference method return?** `Temporal.Duration`.
3. **Why is a month difference not a fixed number of days?** Months have different lengths.

### Coding challenge with solution

Find the calendar difference between two project milestones in months and days.

~~~js
const kickoff = Temporal.PlainDate.from("2027-01-10");
const review = Temporal.PlainDate.from("2027-03-05");
const gap = kickoff.until(review, { largestUnit: "month" });
console.log(`${gap.months} months and ${gap.days} days`);
~~~

| Previous | Next |
| --- | --- |
| [Add and Subtract Temporal Values](191-add-and-subtract-temporal-values.md) | [Compare Temporal Values](193-compare-temporal-values.md) |
## References

- [Temporal.Duration and date differences](https://tc39.es/proposal-temporal/docs/duration.html)
