# Chapter 199 - Review the Temporal API

| Previous | Next |
| --- | --- |
| [Understand Temporal Standards](198-understand-temporal-standards.md) | [Choose the Right Function Form](200-choose-the-right-function-form.md) |

Use this quick reference to choose a Temporal type, recognize common methods, and keep time values clear.

## Choose the right type

| Type | Represents | Common example |
| --- | --- | --- |
| `Temporal.Instant` | Exact point on the UTC timeline | Message received timestamp |
| `Temporal.ZonedDateTime` | Exact time and named local time zone | Appointment in a city |
| `Temporal.PlainDateTime` | Local date and clock time without a zone | Form input before location is known |
| `Temporal.PlainDate` | Calendar date without time | Birthday or due date |
| `Temporal.PlainTime` | Clock time without date | Store opening time |
| `Temporal.PlainYearMonth` | Year and month | Billing month |
| `Temporal.PlainMonthDay` | Recurring month and day | Annual holiday |
| `Temporal.Duration` | Amount of time | Estimated task length |

## Common operations

- Create from standard text with `Type.from(value)`.
- Read fields with properties such as `.year`, `.month`, `.day`, or `.hour` when that type has them.
- Derive a value with `.add()`, `.subtract()`, or `.with()`.
- Compare with static `Type.compare(a, b)` or test value equality with `.equals()`.
- Measure a difference with `.until()` or `.since()`.
- Convert with explicit methods such as `.toInstant()`, `.toPlainDate()`, and `.toZonedDateTimeISO()`.
- Format machine data with `.toString()` and user-facing text with `.toLocaleString()`.

~~~js
const deadline = Temporal.PlainDate.from("2027-04-02");
const reminder = deadline.subtract({ days: 3 });
const isBefore = Temporal.PlainDate.compare(reminder, deadline) < 0;

console.log(reminder.toString());
console.log(isBefore);
~~~

## Safe habits

1. Decide whether the value is a date, local time, exact instant, zoned event, or duration.
2. Supply a time zone when converting a local date-time to an exact instant.
3. Use calendar units for calendar rules and hours or smaller units for elapsed time.
4. Remember Temporal values are immutable.
5. Check runtime support and keep validation at input boundaries.

## Exercises with answers

1. **Which type should represent a timestamp from a server?** Usually `Temporal.Instant`.
2. **Which type should represent an appointment in a particular city?** `Temporal.ZonedDateTime`.
3. **How do you make a localized display string?** Use `.toLocaleString()` with a locale and options.

### Coding challenge with solution

Create a date-only deadline, calculate a reminder three days earlier, and format both for display.

~~~js
const finalDeadline = Temporal.PlainDate.from("2027-04-02");
const reminderDate = finalDeadline.subtract({ days: 3 });

console.log(`Reminder: ${reminderDate.toLocaleString("en-GB", { dateStyle: "long" })}`);
console.log(`Deadline: ${finalDeadline.toLocaleString("en-GB", { dateStyle: "long" })}`);
~~~

| Previous | Next |
| --- | --- |
| [Understand Temporal Standards](198-understand-temporal-standards.md) | [All chapter files](./) |
## References

- [Temporal API documentation](https://tc39.es/proposal-temporal/docs/)
