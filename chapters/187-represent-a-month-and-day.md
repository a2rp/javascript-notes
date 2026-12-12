# Chapter 187 - Represent a Month and Day

| Previous | Next |
| --- | --- |
| [Represent a Year and Month](186-represent-a-year-and-month.md) | [Work with Clock Times](188-work-with-clock-times.md) |

`Temporal.PlainMonthDay` represents a recurring calendar day without a year, such as a birthday or annual holiday. It avoids pretending that a recurring date belongs to one particular year.

## Create and inspect a month-day

~~~js
const holiday = Temporal.PlainMonthDay.from("--12-25");
console.log(holiday.monthCode);
console.log(holiday.day);
console.log(holiday.toString());
~~~

For leap-day dates, a calendar may need a reference year to check whether that date exists. Convert a month-day to a full date by supplying a year.

~~~js
const birthday = Temporal.PlainMonthDay.from("--02-29");
const birthdayInLeapYear = birthday.toPlainDate({ year: 2028 });
console.log(birthdayInLeapYear.toString()); // 2028-02-29
~~~

## Compare recurring dates

~~~js
const winterHoliday = Temporal.PlainMonthDay.from("--12-25");
const sameHoliday = Temporal.PlainMonthDay.from("--12-25");
console.log(winterHoliday.equals(sameHoliday)); // true
~~~

## Exercises with answers

1. **What kind of value fits an annual birthday?** `Temporal.PlainMonthDay`.
2. **Does a `PlainMonthDay` include a year?** No.
3. **How do you create a full date for a given year?** Call `.toPlainDate({ year })`.

### Coding challenge with solution

Store an annual celebration and make a date for the year 2027.

~~~js
const celebration = Temporal.PlainMonthDay.from("--08-14");
const celebrationIn2027 = celebration.toPlainDate({ year: 2027 });
console.log(celebrationIn2027.toString()); // 2027-08-14
~~~

| Previous | Next |
| --- | --- |
| [Represent a Year and Month](186-represent-a-year-and-month.md) | [Work with Clock Times](188-work-with-clock-times.md) |
## References

- [Temporal.PlainMonthDay](https://tc39.es/proposal-temporal/docs/plainmonthday.html)
