# Chapter 185 - Work with Calendar Dates

| Previous | Next |
| --- | --- |
| [Combine Date and Clock Time](184-combine-date-and-clock-time.md) | [Represent a Year and Month](186-represent-a-year-and-month.md) |

`Temporal.PlainDate` represents a calendar date without a time or time zone. Use it for birthdays, due dates, holidays, and other all-day values.

## Create and inspect a date

~~~js
const dueDate = Temporal.PlainDate.from("2027-03-15");
console.log(dueDate.year);
console.log(dueDate.month);
console.log(dueDate.day);
console.log(dueDate.dayOfWeek);
~~~

## Date arithmetic

~~~js
const deadline = dueDate.add({ days: 10 });
const nextMonth = dueDate.add({ months: 1 });
console.log(deadline.toString());
console.log(nextMonth.toString());
~~~

Adding a month to a day that does not exist in the next month constrains the date by default. Pass `{ overflow: "reject" }` to throw instead of silently selecting the nearest valid day.

~~~js
const endOfMonth = Temporal.PlainDate.from("2027-01-31");
const februaryDate = endOfMonth.add({ months: 1 }); // Constrained to February's last day
~~~

## Compare calendar dates

~~~js
const first = Temporal.PlainDate.from("2027-03-15");
const second = Temporal.PlainDate.from("2027-03-20");
console.log(Temporal.PlainDate.compare(first, second)); // -1
~~~

The static compare method returns a negative number, zero, or a positive number for earlier, equal, or later dates.

## Exercises with answers

1. **Which type fits a birthday?** `Temporal.PlainDate`.
2. **Does `PlainDate` know the local time zone?** No.
3. **How can invalid month arithmetic throw instead of constraining?** Use `{ overflow: "reject" }`.

### Coding challenge with solution

Calculate the date ten days after a project start date and format it as ISO text.

~~~js
const projectStart = Temporal.PlainDate.from("2027-03-15");
const reviewDate = projectStart.add({ days: 10 });
console.log(reviewDate.toString()); // 2027-03-25
~~~

| Previous | Next |
| --- | --- |
| [Combine Date and Clock Time](184-combine-date-and-clock-time.md) | [Represent a Year and Month](186-represent-a-year-and-month.md) |
## References

- [Temporal.PlainDate](https://tc39.es/proposal-temporal/docs/plaindate.html)
