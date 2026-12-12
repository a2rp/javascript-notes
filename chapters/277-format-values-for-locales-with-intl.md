| [Previous: Practice with JavaScript Examples](276-practice-with-javascript-examples.md) | [Next: Manage Resources with JavaScript](278-manage-resources-with-javascript.md) |
| --- | ---: |

# 277 - Format Values for Locales with Intl

**Course section:** Modern JavaScript and runtime tools  
**Prerequisites:** Numbers, dates, arrays, and objects.  
**Core idea:** The `Intl` APIs format and compare values according to language and regional conventions without hand-building locale rules.

## Format numbers and currency

~~~js
const amount = 1234567.89;
const indianNumber = new Intl.NumberFormat("en-IN").format(amount);
const rupees = new Intl.NumberFormat("en-IN", {
    style: "currency",
    currency: "INR",
}).format(amount);

console.log(indianNumber, rupees);
~~~

Formatting varies by locale. Do not compare localized strings to determine numeric order, and do not assume punctuation or spacing will be identical on every system.

## Format dates and times

~~~js
const date = new Date("2026-12-05T09:30:00Z");
const formatter = new Intl.DateTimeFormat("en-IN", {
    dateStyle: "long",
    timeStyle: "short",
    timeZone: "Asia/Kolkata",
});

console.log(formatter.format(date));
~~~

Supply a time zone when the displayed zone matters. Without one, formatting uses the environment's default time zone.

## Sort human-readable text

~~~js
const names = ["Zoya", "Asha", "Émile"];
const collator = new Intl.Collator("en", { sensitivity: "base" });
console.log(names.toSorted(collator.compare));
~~~

`Intl.Collator` compares strings according to locale rules. Its options can control case, accents, and numeric segments such as `item2` and `item10`.

## Other useful formatters

- `Intl.RelativeTimeFormat` formats values such as "in 3 days".
- `Intl.ListFormat` formats a list in a locale-aware way.
- `Intl.PluralRules` helps select locale-appropriate singular or plural messages.
- `formatToParts()` returns the pieces of a formatted value for custom presentation.

Reuse formatter instances when formatting many values with the same options.

## Solved review

1. **What problem does `Intl.NumberFormat` solve?** It formats numeric values according to locale conventions, including currency and grouping.
2. **Why set `timeZone` explicitly?** To make the intended displayed time zone clear instead of relying on the user's environment.
3. **Which API helps sort names by language rules?** `Intl.Collator`.

## Solved exercise

Format a percentage with one decimal place:

~~~js
const percent = new Intl.NumberFormat("en", {
    style: "percent",
    maximumFractionDigits: 1,
}).format(0.237);
console.log(percent);
~~~

The value is displayed as a localized percentage with one decimal digit.

## Solved coding challenge

Sort version-like item labels naturally and show a localized count:

~~~js
const labels = ["Chapter 2", "Chapter 11", "Chapter 1"];
const collator = new Intl.Collator("en", { numeric: true });
const sorted = labels.toSorted(collator.compare);
const count = new Intl.NumberFormat("en-IN").format(sorted.length);

console.log(sorted, count);
~~~

Numeric collation sorts chapters in number order, and the count uses the requested locale's number format.

| [Previous: Practice with JavaScript Examples](276-practice-with-javascript-examples.md) | [Next: Manage Resources with JavaScript](278-manage-resources-with-javascript.md) |
| --- | ---: |
## References

- [Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl)
