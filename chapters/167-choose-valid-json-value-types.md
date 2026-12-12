# Chapter 167 - Choose Valid JSON Value Types

| Previous | Next |
| --- | --- |
| [Write Valid JSON Syntax](166-write-valid-json-syntax.md) | [Parse JSON into JavaScript Values](168-parse-json-into-javascript-values.md) |

JSON supports strings, numbers, objects, arrays, booleans, and `null`. Objects and arrays can contain nested values of these same types.

~~~json
{
    "member": "Lena",
    "age": 28,
    "verified": true,
    "nickname": null,
    "interests": ["music", "hiking"],
    "address": { "city": "Jaipur", "postalCode": "302001" }
}
~~~

Postal codes are often strings because they may begin with zero or contain letters. Choose a type based on how the value is used, not how it looks.

## Values JSON cannot represent directly

JSON has no `undefined`, function, symbol, `BigInt`, `NaN`, or infinity value. Dates are represented as strings. Convert special values deliberately before serialization and convert them back after parsing if needed.

~~~js
const record = { createdAt: new Date().toISOString(), count: 3 };
const text = JSON.stringify(record);
const restored = JSON.parse(text);
restored.createdAt = new Date(restored.createdAt);
~~~

In object properties, `undefined` and functions are normally omitted by `JSON.stringify()`. In arrays, those entries become `null`. `NaN` and infinities become `null`. Do not rely on accidental conversions for important data.

## Exercises with answers

1. **Which JSON type represents absence of a value?** `null`.
2. **Can JSON contain a function?** No.
3. **How should a date be represented in JSON?** As a string, often a standardized ISO date string.

### Coding challenge with solution

Create JSON-compatible data for an event with a date and optional venue.

~~~js
const eventRecord = {
    title: "Code circle",
    startsAt: new Date("2026-12-12T10:00:00Z").toISOString(),
    venue: null,
    seats: 24,
};

const eventJson = JSON.stringify(eventRecord);
console.log(eventJson);
~~~

| Previous | Next |
| --- | --- |
| [Write Valid JSON Syntax](166-write-valid-json-syntax.md) | [Parse JSON into JavaScript Values](168-parse-json-into-javascript-values.md) |
## References

- [JSON data types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON#javascript_and_json_differences)
