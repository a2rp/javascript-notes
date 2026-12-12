# Chapter 186 - Represent a Year and Month

| Previous | Next |
| --- | --- |
| [Work with Calendar Dates](185-work-with-calendar-dates.md) | [Represent a Month and Day](187-represent-a-month-and-day.md) |

`Temporal.PlainYearMonth` represents a year and month without a particular day or time. It is useful for monthly reports, billing periods, or a credit card expiry month.

## Create a year-month value

~~~js
const reportMonth = Temporal.PlainYearMonth.from("2027-03");
console.log(reportMonth.year); // 2027
console.log(reportMonth.month); // 3
console.log(reportMonth.toString());
~~~

It can also be created from an object. Some calendar systems need an extra reference day to fully identify a month, so preserving a value's calendar information matters when working beyond the ISO calendar.

~~~js
const billingMonth = Temporal.PlainYearMonth.from({ year: 2027, month: 3 });
~~~

## Move between months

~~~js
const previousMonth = reportMonth.subtract({ months: 1 });
const nextQuarterMonth = reportMonth.add({ months: 3 });
console.log(previousMonth.toString());
console.log(nextQuarterMonth.toString());
~~~

`PlainYearMonth` is immutable. Arithmetic returns a new year-month value.

## Exercises with answers

1. **When is `PlainYearMonth` useful?** When the day and time are not part of the data, such as a monthly report period.
2. **Does it represent a specific instant?** No.
3. **What does `.add({ months: 3 })` return?** A new year-month three months later.

### Coding challenge with solution

Show the current report month and the next month.

~~~js
const currentReportMonth = Temporal.PlainYearMonth.from("2027-03");
const nextReportMonth = currentReportMonth.add({ months: 1 });
console.log(`Current: ${currentReportMonth}`);
console.log(`Next: ${nextReportMonth}`);
~~~

| Previous | Next |
| --- | --- |
| [Work with Calendar Dates](185-work-with-calendar-dates.md) | [Represent a Month and Day](187-represent-a-month-and-day.md) |
## References

- [Temporal.PlainYearMonth](https://tc39.es/proposal-temporal/docs/plainyearmonth.html)
