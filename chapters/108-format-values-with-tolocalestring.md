# Chapter 108 - Format Values with toLocaleString

| Previous | Next |
| --- | --- |
| [Convert Values with toString](107-convert-values-with-tostring.md) | [Understand JavaScript Type Coercion](109-understand-javascript-type-coercion.md) |

`toLocaleString()` produces a string formatted for a locale. It is useful for displaying numbers, currencies, dates, and some collections in a reader-friendly way.

## Format numbers

~~~js
const amount = 1234567.89;
console.log(amount.toLocaleString("en-US"));
console.log(amount.toLocaleString("de-DE"));
~~~

The separators differ by locale. Available locale data depends on the JavaScript environment.

## Format currency and percentages

~~~js
const price = 2499.5;
console.log(price.toLocaleString("en-IN", {
    style: "currency",
    currency: "INR",
}));

console.log((0.82).toLocaleString("en-US", {
    style: "percent",
    maximumFractionDigits: 0,
})); // "82%"
~~~

Use `Intl.NumberFormat` when formatting many values with the same options.

~~~js
const money = new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "USD",
});
console.log(money.format(19.5));
~~~

## Format dates

~~~js
const date = new Date("2026-04-12T12:00:00Z");
console.log(date.toLocaleDateString("en-GB"));
console.log(date.toLocaleString("en-US", {
    dateStyle: "medium",
    timeStyle: "short",
    timeZone: "UTC",
}));
~~~

For stable output in examples or tests, specify the locale and relevant options instead of relying on the user's defaults.

## Exercises

1. Format `1250000` with the `en-IN` locale.
2. Format `0.35` as a percentage with no decimal places.
3. Why should display formatting be separated from calculations?

### Coding challenge

Build a reusable formatter for prices in Indian rupees and format two amounts.

~~~js
const rupees = new Intl.NumberFormat("en-IN", {
    style: "currency",
    currency: "INR",
    maximumFractionDigits: 0,
});

console.log(rupees.format(850));
console.log(rupees.format(12750));
~~~

Keep numeric values as numbers for calculations. Format them only when presenting them to people.

| Previous | Next |
| --- | --- |
| [Convert Values with toString](107-convert-values-with-tostring.md) | [Understand JavaScript Type Coercion](109-understand-javascript-type-coercion.md) |
## References

- [Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)
