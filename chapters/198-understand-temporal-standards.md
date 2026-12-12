# Chapter 198 - Understand Temporal Standards

| Previous | Next |
| --- | --- |
| [Migrate Existing Date Code](197-migrate-existing-date-code.md) | [Review the Temporal API](199-review-the-temporal-api.md) |

Temporal is a standardized JavaScript date and time API. Its design builds on established calendar and timestamp formats, while giving JavaScript types for concepts such as exact instants, local dates, durations, and named time zones.

## Standards in everyday code

- ISO 8601 provides widely used date, time, and duration representations.
- RFC 3339 defines an Internet timestamp profile using an explicit UTC marker or offset.
- RFC 9557 extends timestamp text to carry information such as a named time zone or calendar annotation.
- IANA time-zone identifiers such as `Asia/Kolkata` connect local time to regional time-zone rules.

~~~js
const exact = Temporal.Instant.from("2027-04-02T10:00:00Z");
const regional = Temporal.ZonedDateTime.from(
    "2027-04-02T15:30+05:30[Asia/Kolkata]",
);
console.log(exact.toString());
console.log(regional.toString());
~~~

## Proposal and implementation status

Temporal has reached TC39 Stage 4, the final proposal stage for inclusion in ECMAScript. Stage 4 does not mean every browser or runtime has implemented it. Check the runtimes you support and use a compatible polyfill when required.

Temporal uses an ISO calendar by default, and it can represent other calendars. Time-zone rules come from the runtime's time-zone database and may change as governments update local rules. For reproducible output, decide what zone and calendar your application needs and preserve them in data.

## Exercises with answers

1. **What does Stage 4 mean in the TC39 proposal process?** The proposal is at the final stage for inclusion in the ECMAScript standard.
2. **Does Stage 4 guarantee every deployed runtime supports Temporal?** No, implementation availability still varies.
3. **Why preserve a named time zone instead of only an offset?** The name carries regional rules that can change across dates.

### Coding challenge with solution

Create a zoned value that preserves the region's rules and output it as a standard string.

~~~js
const regionalEvent = Temporal.ZonedDateTime.from(
    "2027-04-02T15:30+05:30[Asia/Kolkata]",
);
console.log(regionalEvent.toString());
console.log(regionalEvent.timeZoneId); // Asia/Kolkata
~~~

| Previous | Next |
| --- | --- |
| [Migrate Existing Date Code](197-migrate-existing-date-code.md) | [Review the Temporal API](199-review-the-temporal-api.md) |
## References

- [TC39 Temporal proposal](https://github.com/tc39/proposal-temporal)
