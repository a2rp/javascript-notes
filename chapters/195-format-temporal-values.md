# Chapter 195 - Format Temporal Values

| Previous | Next |
| --- | --- |
| [Convert Between Temporal Types](194-convert-between-temporal-types.md) | [Avoid Common Temporal Mistakes](196-avoid-common-temporal-mistakes.md) |

Choose a format based on its purpose. `toString()` produces a standardized representation that can often be parsed again. `toLocaleString()` produces language-sensitive text for people. Do not use localized text as a machine data format.

## Standard string output

~~~js
const time = Temporal.PlainTime.from("14:30:15.123456789");
console.log(time.toString());
console.log(time.toString({ smallestUnit: "minute" }));
console.log(time.toString({ fractionalSecondDigits: 3 }));
~~~

A zoned string can include an offset, named time zone, and calendar annotation. Preserve these when later code needs those rules.

~~~js
const event = Temporal.ZonedDateTime.from(
    "2027-04-02T14:30+05:30[Asia/Kolkata]",
);
console.log(event.toString());
~~~

## Localized display

~~~js
const date = Temporal.PlainDate.from("2027-04-02");
console.log(date.toLocaleString("en-GB", { dateStyle: "full" }));

const zoned = Temporal.ZonedDateTime.from(
    "2027-04-02T14:30+05:30[Asia/Kolkata]",
);
console.log(zoned.toLocaleString("en-IN", { dateStyle: "medium", timeStyle: "short" }));
~~~

`Intl.DateTimeFormat` can format many Temporal types. For `ZonedDateTime`, use its `toLocaleString()` so the object's zone is not confused with a separately configured zone. For a `PlainDateTime`, no zone exists to format.

## Exercises with answers

1. **Which method is suited to a language-sensitive display?** `toLocaleString()`.
2. **Should localized display text be stored as a canonical timestamp?** No, store a standard representation such as a Temporal `toString()` value.
3. **Why use `ZonedDateTime.toLocaleString()` directly?** It preserves the zone associated with the value for the display.

### Coding challenge with solution

Show a specific date in a human-friendly British English format and retain a machine-readable version.

~~~js
const launchDate = Temporal.PlainDate.from("2027-04-02");
const machineValue = launchDate.toString();
const displayValue = launchDate.toLocaleString("en-GB", { dateStyle: "long" });
console.log(`For display: ${displayValue}`);
console.log(`For data: ${machineValue}`);
~~~

| Previous | Next |
| --- | --- |
| [Convert Between Temporal Types](194-convert-between-temporal-types.md) | [Avoid Common Temporal Mistakes](196-avoid-common-temporal-mistakes.md) |
## References

- [Temporal string formatting](https://tc39.es/proposal-temporal/docs/strings.html)
