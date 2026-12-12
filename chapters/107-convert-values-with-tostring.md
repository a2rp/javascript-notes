# Chapter 107 - Convert Values with toString

| Previous | Next |
| --- | --- |
| [Work Safely with NaN](106-work-safely-with-nan.md) | [Format Values with toLocaleString](108-format-values-with-tolocalestring.md) |

Many JavaScript values have a `toString()` method that returns a string representation. Call it when you want an explicit textual form.

## Convert common values

~~~js
console.log((42).toString()); // "42"
console.log(true.toString()); // "true"
console.log(["red", "blue"].toString()); // "red,blue"
~~~

For a number, `toString(radix)` can represent it in another base:

~~~js
console.log((255).toString(16)); // "ff"
console.log((10).toString(2)); // "1010"
~~~

## Convert with String()

Calling a method on `null` or `undefined` throws an error. The global `String()` function can convert these values safely.

~~~js
console.log(String(null)); // "null"
console.log(String(undefined)); // "undefined"
~~~

An object may define its own `toString()` method. The default object method often returns a general label that is not useful as user-facing content.

~~~js
const point = {
    x: 3,
    y: 7,
    toString() {
        return `(${this.x}, ${this.y})`;
    },
};

console.log(point.toString()); // "(3, 7)"
~~~

## String conversion is not JSON serialization

`toString()` is not a replacement for `JSON.stringify()` when a structured JSON representation is needed.

~~~js
const settings = { darkMode: true };
console.log(String(settings)); // usually "[object Object]"
console.log(JSON.stringify(settings)); // "{\"darkMode\":true}"
~~~

## Exercises

1. Convert `255` to a hexadecimal string using `toString()`.
2. Why is `String(null)` safer than `null.toString()`?
3. How does `JSON.stringify()` differ from `String()` for a plain object?

### Coding challenge

Create a `temperature` object whose `toString()` produces a readable value with its unit.

~~~js
const temperature = {
    value: 21,
    unit: "C",
    toString() {
        return `${this.value}°${this.unit}`;
    },
};

console.log(String(temperature)); // 21°C
~~~

| Previous | Next |
| --- | --- |
| [Work Safely with NaN](106-work-safely-with-nan.md) | [Format Values with toLocaleString](108-format-values-with-tolocalestring.md) |
## References

- [Object.prototype.toString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/toString)
