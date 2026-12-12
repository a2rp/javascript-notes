# Chapter 109 - Understand JavaScript Type Coercion

| Previous | Next |
| --- | --- |
| [Format Values with toLocaleString](108-format-values-with-tolocalestring.md) | [Convert Values Explicitly](110-convert-values-explicitly.md) |

Type coercion is JavaScript converting a value from one type to another. Some conversions happen automatically during an operation. Knowing these rules helps explain surprising results.

## The plus operator

When either operand becomes a string, `+` joins text. Otherwise it can add numbers.

~~~js
console.log(2 + 3); // 5
console.log("2" + 3); // "23"
console.log(2 + "3"); // "23"
console.log(2 + 3 + " items"); // "5 items"
console.log("items: " + 2 + 3); // "items: 23"
~~~

Use parentheses or explicit conversion to make the intended operation clear.

## Numeric operators

Operators such as `-`, `*`, and `/` attempt numeric conversion.

~~~js
console.log("9" - 4); // 5
console.log("6" * "2"); // 12
console.log("pear" - 1); // NaN
~~~

## Truthy and falsy values

Conditions convert values to booleans. Common falsy values are `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`. Most other values are truthy, including empty arrays and empty objects.

~~~js
if ([]) console.log("An empty array is truthy");
if ({}) console.log("An empty object is truthy");
~~~

The logical OR operator returns one of its operands, not necessarily a boolean:

~~~js
const label = "" || "Untitled"; // "Untitled"
const count = 0 || 10; // 10
~~~

Use `??` when the fallback should apply only to null or undefined.

~~~js
const visibleCount = 0 ?? 10; // 0
~~~

## Prefer strict comparisons

Loose equality `==` can coerce operands before comparison. Strict equality `===` checks without that conversion.

~~~js
console.log(5 == "5"); // true
console.log(5 === "5"); // false
~~~

Prefer `===` and `!==` so the compared types remain clear.

## Exercises

1. Predict the results of `"4" + 1` and `"4" - 1`.
2. Is an empty array truthy or falsy?
3. Which comparison operator avoids coercing the two values?

### Coding challenge

Write a function that uses a zero-preserving fallback for a page size.

~~~js
function getPageSize(value) {
    return value ?? 20;
}

console.log(getPageSize(0)); // 0
console.log(getPageSize(undefined)); // 20
~~~

The nullish coalescing operator preserves `0`, unlike `value || 20`.

| Previous | Next |
| --- | --- |
| [Format Values with toLocaleString](108-format-values-with-tolocalestring.md) | [Convert Values Explicitly](110-convert-values-explicitly.md) |
## References

- [Type coercion](https://developer.mozilla.org/en-US/docs/Glossary/Type_coercion)
